> 🛠️ [트러블 슈팅](%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85) · 관련 도메인: [회원 · 인증](Member-Auth)

## 한 줄 요약
로컬에서는 잘 되던 로그인·변경 요청이 배포 환경에서는 CORS 오류로 막혔다. 프론트(`dev.imhungry.click`)와 백엔드(`api-dev.imhungry.click`)의 도메인이 달라, 쿠키 기반 인증과 CSRF 토큰이 동작하지 않았기 때문이다. **CloudFront에서 `/api/*` 경로를 백엔드로 프록시**해 프론트와 백엔드를 같은 도메인으로 묶어 해결했다.

## 상황
- 인증은 **HttpOnly 쿠키**(`access_token`, `refresh_token`)로 하고, CSRF는 Spring Security `csrf.spa()`로 막는다.
  - 서버가 `XSRF-TOKEN` 쿠키를 내려 주면, 프론트가 그 값을 `X-XSRF-TOKEN` 헤더에 담아 보내고, 서버가 둘을 비교한다.
- **로컬**: Vite 개발 서버 프록시가 `/api` 요청을 백엔드로 넘겨, 브라우저 입장에서는 프론트와 API가 같은 출처였다. → 정상 동작
- **배포**: 프론트는 `dev.imhungry.click`(S3·CloudFront), API는 `api-dev.imhungry.click`(EC2)로 도메인이 나뉘었다. → CORS 오류로 요청이 막힘

## 원인
프론트와 백엔드가 **다른 출처**가 되면서 세 가지가 동시에 깨졌다.

| 깨진 것 | 이유 |
| --- | --- |
| API 응답 | 백엔드는 같은 출처를 전제로 만들어 CORS 설정이 없다. 브라우저가 다른 출처 응답을 막는다 |
| 인증 쿠키 | `api-dev` 도메인에서 발급한 쿠키라, 다른 출처 요청에 실어 보내려면 CORS 자격 증명 설정이 따로 필요하다 |
| CSRF 헤더 | `XSRF-TOKEN` 쿠키는 `api-dev` 도메인 쿠키라 `dev.imhungry.click`의 JS(`document.cookie`)가 읽을 수 없다. 헤더에 담을 값이 없으니 변경 요청이 403으로 막힌다 |

즉 "쿠키는 같은 출처에서만 자연스럽게 쓰인다"는 전제로 만든 인증 구조가, 배포에서 출처가 갈리면서 통째로 동작하지 않았다.

## 해결: CloudFront로 같은 도메인 아래에 두기
백엔드에 CORS를 열고 쿠키 도메인을 손보는 대신, **CloudFront 앞단에서 경로로 나눠** 프론트와 API를 같은 도메인 아래에 두었다. 로컬의 Vite 프록시와 같은 구조를 배포에도 만든 셈이다.

```mermaid
flowchart LR
    B["브라우저<br/>dev.imhungry.click"] --> CF["CloudFront"]
    CF -- "/* (기본)" --> S3["S3<br/>프론트 정적 파일"]
    CF -- "/api/*" --> API["api-dev.imhungry.click<br/>Caddy → Spring Boot"]
```

| 요청 경로 | CloudFront가 보내는 곳 |
| --- | --- |
| `dev.imhungry.click/*` | S3 (프론트) |
| `dev.imhungry.click/api/*` | `api-dev.imhungry.click` (백엔드, SSE 포함) |

브라우저는 모든 요청을 `dev.imhungry.click`으로만 보내므로 **CORS 자체가 필요 없어지고**, 쿠키도 같은 도메인 쿠키로 오간다.

### 프론트 설정
- 운영 환경 변수 `VITE_API_BASE_URL`을 **비워 두어**(`.env.production`), API를 `/api/...` 상대 경로로 부른다. 그러면 요청이 항상 CloudFront(같은 도메인)를 거친다.
- `src/common/api/axiosInstance.ts`
  - `withCredentials: true`로 쿠키를 함께 보낸다.
  - API와 같은 출처라 axios가 `XSRF-TOKEN` 쿠키를 읽어 `X-XSRF-TOKEN` 헤더를 **자동으로** 붙인다.
  - 변경 요청(GET·HEAD·OPTIONS 외)인데 `XSRF-TOKEN` 쿠키가 없으면, 먼저 `GET /api/auth/csrf`로 발급받는다. 동시에 여러 요청이 와도 발급은 한 번만 한다.
  - 403 `AUTH_002`(토큰 불일치)를 받으면 토큰을 다시 받아 **한 번만** 재시도한다.

## 결과
- 배포 환경에서도 로그인, 토큰 갱신, 변경 요청, SSE(AI 상담·알림)가 로컬과 같은 방식으로 동작한다.
- 백엔드에 CORS 설정을 추가하지 않아도 된다. 회원 설계 문서에도 "프론트와 API가 같은 출처라 CORS 설정은 없다"로 정리했다.

## 배운 것
- **로컬 프록시가 숨겨 주던 문제**는 배포에서 처음 드러난다. 로컬에서 Vite 프록시로 같은 출처를 만들었다면, 배포에도 같은 구조가 있어야 한다.
- 쿠키 기반 인증과 CSRF(쿠키 → 헤더) 방식은 **같은 출처를 전제**로 한다. 도메인을 나눌 거라면 CORS·쿠키 도메인·CSRF 헤더를 함께 설계해야 한다.
- 출처를 하나로 묶으면 CORS·쿠키·CSRF 문제가 한꺼번에 사라진다.
