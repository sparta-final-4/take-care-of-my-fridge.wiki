> 🛠️ [트러블 슈팅](%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85) · 관련 도메인: [AI 상담](AI-Chat)

## 한 줄 요약
로그인한 사용자의 AI 상담 스트리밍이 끝나는 순간, Spring이 내부적으로 요청을 한 번 더 처리하면서 **인증 정보 없이 보안 필터를 다시 타서** `Access Denied`가 났다. 평소엔 답이 다 나간 뒤라 화면에 티가 안 났지만, **답이 나가기 전에 실패하면 연결이 그냥 끊겼다.**

## 상황
- AI 상담 답을 **SSE로 스트리밍** (`POST /api/chat-sessions/{id}/messages`, 컨트롤러가 `Flux` 반환)
- 인증은 **JWT 쿠키 + `STATELESS`** (세션에 인증 정보를 저장하지 않음)
- 프론트를 붙이고 메시지를 보내자 서버 로그에 이런 에러가 찍혔다.

```java
Caused by: org.springframework.security.authorization.AuthorizationDeniedException: Access Denied
Unable to handle the Spring Security Exception because the response is already committed
```

이상한 점은 **화면은 정상**이었다는 것. 답도 끝까지 잘 나왔다.

## 원인
`Flux`를 반환하면 Spring MVC는 응답을 **비동기**로 처리한다. 흐름은 이렇다.

```text
① 처음 요청 (REQUEST)
   JwtCookieFilter가 쿠키로 인증 → 컨트롤러가 Flux 반환
② 스트리밍 중
   AI 조각을 응답에 바로 씀 (보안 필터를 다시 거치지 않음) → 화면에 답이 다 보임
③ 스트림이 끝난 뒤 (ASYNC 디스패치)
   Spring이 마무리하려고 요청을 한 번 더 필터 체인에 태움
   → JwtCookieFilter는 OncePerRequestFilter라 ASYNC 디스패치는 기본으로 건너뜀
   → STATELESS라 이전 인증 정보도 없음
   → AuthorizationFilter가 "인증 안 됨"으로 판단 → Access Denied
```

`AuthorizationFilter`는 기본적으로 **모든 디스패치 종류**(REQUEST·ASYNC·ERROR)에 적용되는데, 인증을 채우는 JWT 필터는 ASYNC를 건너뛰니 **③에서만 인증이 비어 있었던** 것이다.

## 왜 숨어 있었나
| 상황 | 결과 |
| --- | --- |
| 답이 끝까지 나간 뒤 ③에서 막힘 (평소) | 응답이 이미 나가서 **화면 정상**, 로그에만 에러 |
| **답이 나가기 전에** 문제 (AI 오류·타임아웃 → 에러 디스패치) | 에러 응답 대신 **403이 나가거나 연결이 끊김** → 화면은 답 없이 멈춤 |

처음 연결할 때 겪은 "답이 안 오고 끊기는" 증상이 바로 두 번째 경우였다. 평소 테스트로는 재현이 안 돼서 원인을 잡기 어려웠다.

## 고민: 어디를 고칠까
| 방법 | 내용 | 판단 |
| --- | --- | --- |
| A. `JwtCookieFilter`에서 `shouldNotFilterAsyncDispatch()`를 `false`로 | ASYNC 디스패치에서도 쿠키로 다시 인증 | 매 디스패치마다 다시 인증, **인증 담당자 파일** 수정 |
| **B. `SecurityConfig`에서 ASYNC·ERROR 디스패치 허용** | 처음 요청에서 이미 인증했으니 내부 재처리는 통과 | **Spring Security 권장 방식**, 한 곳만 수정 |

처음엔 둘 다 넣었는데, 같은 문제를 **두 군데서 막는** 셈이라 B만 남기고 A는 되돌렸다.

## 검증: 정말 이 설정이 필요한가
나중에 "설정을 지워도 화면이 멀쩡한데 필요 없는 거 아닌가?"라는 의문이 들어서 **일부러 지우고** 다시 보냈다.

```text
설정 제거 → 메시지 전송 → 화면 정상 → 로그에 AuthorizationDeniedException: Access Denied
```

화면이 멀쩡한 건 **답이 다 나간 뒤에 막혀서**였고, 설정은 실제로 필요하다는 걸 확인했다.

## 해결
```java
.authorizeHttpRequests(auth -> auth
        .dispatcherTypeMatchers(DispatcherType.ASYNC, DispatcherType.ERROR).permitAll()
        // ... 기존 규칙
)
```
- 처음 요청(REQUEST)에서는 지금처럼 쿠키 인증과 권한 검사를 그대로 한다.
- 그 요청이 이어지는 **내부 재처리**(ASYNC·ERROR)만 통과시킨다. 외부에서 이 디스패치로 바로 들어올 방법은 없어서 우회 경로가 되지 않는다.

## 배운 것
- `Flux`·`SseEmitter`처럼 **비동기 응답**을 쓰면, 한 요청이 필터 체인을 **여러 번** 탄다.
- `STATELESS` 보안에서는 그 두 번째 통과 때 인증 정보가 없다.
- **평소엔 안 보이고 실패할 때만 터지는 문제**는 설정을 지워 보고 로그로 확인해야 원인이 확실해진다.
