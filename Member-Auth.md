> 👤 **회원이 이메일로 가입·로그인하고 자기 정보와 맛 선호를 관리하며, 관리자는 회원을 관리자로 승격하는** 회원·인증 도메인입니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/member`, `domain/auth`, `domain/admin`(회원 관리·작업 이력), `global`(보안 설정) |
| 주요 테이블 | `members`, `member_tastes`, `refresh_sessions`, `admin_audit_logs` |
| 외부 연동 | Spring Security, JWT(HS256), HttpOnly 쿠키 + CSRF |

---

## 1. 무엇을 하나요
- **회원가입**: 이메일·비밀번호·닉네임·전화번호(셋 다 중복 불가)와 맛 선호(짠맛·단맛·매운맛·감칠맛·슴슴한맛)를 받습니다. 역할은 항상 `USER`입니다.
- **로그인·로그아웃**: 쿠키 기반 JWT로 로그인하고, 30분 동안 사용이 없으면 로그아웃됩니다.
- **내 정보**: 닉네임·비밀번호·맛 선호를 바꿉니다. 비밀번호를 바꾸면 다른 기기 세션은 끊고 지금 세션은 유지합니다.
- **관리자**: 첫 관리자는 환경 변수로 서버 시작 때 한 번 만들고, 이후 관리자가 회원을 승격합니다. 승격은 작업 이력에 남습니다.

## 2. 핵심 흐름

### 토큰 · 세션 구조
```mermaid
sequenceDiagram
    actor U as 브라우저
    participant A as 인증
    participant DB as refresh_sessions
    U->>A: POST /api/auth/login
    A->>DB: 세션 행 생성 (갱신 토큰은 해시만 저장)
    A-->>U: access_token(15분) · refresh_token(최대 7일) 쿠키
    U->>A: 보호 API 호출
    A->>A: 서명 · 만료 · 세션 ID 확인<br/>30분 미사용이면 401
    A->>DB: 마지막 사용 시각 갱신
    U->>A: POST /api/auth/refresh (+ CSRF 헤더)
    A->>DB: 세션 행 잠금 → 새 갱신 토큰으로 교체
    A-->>U: 새 쿠키 (최초 로그인부터 7일 한도는 그대로)
```

### 회원 상태
| 현재 | 행동 | 결과 |
|---|---|---|
| (없음) | 회원가입 | `ACTIVE` · `USER` |
| `ACTIVE` | 로그인 | 세션 생성 |
| `SUSPENDED` | 로그인 | 비밀번호가 맞을 때만 정지 안내, 세션 없음 |
| `ACTIVE` · `USER` | 관리자 승격 (요청자 ADMIN) | `ACTIVE` · `ADMIN` |

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| POST | `/api/members` | 회원가입 |
| GET | `/api/members/email-availability` · `/nickname-availability` | 중복 확인 |
| GET | `/api/members/me` | 내 정보 |
| PATCH · PUT | `/api/members/me/nickname` · `/password` · `/tastes` | 닉네임 · 비밀번호 · 맛 선호 변경 |
| GET | `/api/auth/csrf` | CSRF 토큰 |
| POST | `/api/auth/login` · `/refresh` · `/logout` | 로그인 · 토큰 갱신 · 로그아웃 |
| GET | `/api/admin/members` | 회원 목록 (관리자) |
| POST | `/api/admin/members/{memberId}/promotion` | 관리자 승격 |
| GET | `/api/admin/audit-logs` | 관리자 작업 이력 |

전체 요청·응답과 쿠키 속성은 [회원·인증·관리자 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/member-auth-admin-api.md)를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 전체 | 로그인 회원 ID · 역할 (요청마다 DB 역할로 검사) |
| 후기 | 작성자 닉네임 |
| AI 상담 | 선호 맛 |
| 할인 행사 | 번개 드롭 알림 대상(정지되지 않은 일반 회원) |
| 관리자 분석 | 할인 분석 실행·검토·행사 등록 작업 이력 |

## 5. 기술 포인트
- **무상태 JWT + 서버 세션**: 토큰은 JWT지만 액세스 토큰에 세션 ID를 담아 서버에서 폐기(로그아웃·비밀번호 변경)와 30분 미사용 만료를 걸 수 있게 했습니다.
- **갱신 토큰 회전**: 갱신할 때마다 새 토큰으로 바꾸고 해시만 저장합니다. 같은 토큰으로 동시에 갱신하면 세션 행 잠금으로 한 요청만 성공하고, 프론트는 동시 갱신을 한 번으로 모읍니다.
- **쿠키 + CSRF**: 토큰은 쿠키로 주고, 가입·로그인을 뺀 변경 요청은 CSRF 헤더를 확인합니다. 프론트와 API가 같은 출처라 CORS 설정은 없습니다.
- **권한**: `/api/admin/**`는 ADMIN만 씁니다(익명 401, USER 403). 역할은 요청마다 DB에서 읽어 승격이 바로 반영됩니다.
- **중복 가입 방지**: 화면 중복 확인 위에 DB 유니크 제약으로 동시 가입을 막습니다. 별도 분산 락은 두지 않습니다.
- **안전한 첫 관리자**: 환경 변수 세 개가 모두 있을 때만, 관리자가 없을 때 한 번 만듭니다. 기존 회원을 관리자로 바꾸지 않고, 값이 하나만 남으면 서버가 뜨지 않습니다.
- **로그인 실패 문구 통일**: 없는 이메일과 틀린 비밀번호를 같은 문구로 안내해 가입 여부를 드러내지 않습니다.

## 6. 관련 문서
- 설계: [회원 도메인 설계](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/member.md)
- API: [회원·인증·관리자 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/member-auth-admin-api.md)
- 함께 보기: [관리자 & 판매 분석](Admin-Analytics)
