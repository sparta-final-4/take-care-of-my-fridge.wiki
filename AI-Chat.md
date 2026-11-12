> 🤖 **냉장고 재료와 취향으로 오늘 먹을 요리를 추천받고, 레시피·재료·장보기를 물어보는** 실시간 AI 상담 도메인입니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/chat` |
| 주요 테이블 | `chat_sessions`, `chat_messages`, `chat_recommendations` |
| 외부 연동 | Spring AI + OpenAI(`gpt-4o-mini`), Redis(답 받기 잠금·하루 횟수·직전 추천), Elasticsearch(추천 후보) |

---

## 1. 무엇을 하나요
- **자연어 상담**: "퇴근하고 맥주랑 먹을 매콤한 안주"처럼 말하면 의도와 조건(맛·분류·시간·재료)을 뽑아 추천합니다.
- **추천 카드**: 레시피 카드 3개와 추천 이유, 장볼 재료 상품, 밀키트 카드를 함께 보여 줍니다.
- **이어지는 대화**: "좀 더 매운 걸로", "두 번째 거 어떻게 만들어?"처럼 직전 추천을 기준으로 다시 추천하거나 자세히 설명합니다.
- **냉장고 보기·사기**: "냉장고에 뭐 남았어?", "장바구니에 담아줘" 같은 말은 냉장고·상품 답으로 바꿉니다.
- **실시간 스트리밍**: 답을 SSE로 타자 치듯 보냅니다.
- **상담 보관**: 세션별로 대화를 저장해 다시 열어 봅니다. 마지막 대화 뒤 30분이 지나면 만료되고, 요리를 완료하면 상담이 끝납니다.

## 2. 핵심 흐름

### 메시지 하나 처리
```mermaid
sequenceDiagram
    actor U as 회원
    participant C as 상담
    participant R as Redis
    participant AI as OpenAI
    U->>C: 메시지 보내기
    C->>C: 상담 확인 (본인 · 진행 중 · 30분 이내)
    C->>R: 답 받기 잠금 SET NX (150초)
    alt 이미 답 받는 중
        C-->>U: 409 CHAT_009
    end
    C->>C: 단어 차단 (AI 호출 없음)
    C->>R: 하루 횟수 차감 (30회)
    C->>AI: 의도 판단
    C->>C: 서버 단어 안전망으로 의도 보정
    C->>AI: 답 생성 (스트리밍)
    AI--)U: SSE 이벤트 (카드 · 글 조각)
    C->>C: 사용자 말 + 답 저장
    C--)U: done
    C->>R: 잠금 해제 (토큰이 같을 때만)
```

### 의도 종류
| 의도 | 뜻 |
|---|---|
| `RECOMMEND` | 새 추천 |
| `REFINE` | 직전 추천 조건을 바꿔 다시 추천 |
| `RECIPE_DETAIL` | 추천한 레시피 하나 자세히 |
| `GENERAL` | 일반 질문 (AI 의도 판단이 실패해도 여기로) |
| `FRIDGE` · `SHOP` | 냉장고 보기 · 사기 |
| `OFF_TOPIC` · `BLOCKED` · `SELF_HARM` | AI 답 없이 서버 안내 답 |

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| POST | `/api/chat-sessions` | 상담 시작 |
| GET | `/api/chat-sessions` · `/api/chat-sessions/{sessionId}` | 상담 목록·상세 |
| PATCH | `/api/chat-sessions/{sessionId}/complete` | 상담 끝내기 |
| POST | `/api/chat-sessions/{sessionId}/messages` | 메시지 보내기 (SSE 응답) |
| GET | `/api/chat-sessions/{sessionId}/messages` | 대화 기록 |

의도별 SSE 이벤트 순서는 [AI 상담 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/chat-api.md)를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 냉장고 | 보유·임박 재료, 냉장고 보기 답 |
| 레시피·재료 | 추천 후보, 재료 사전(알레르기 넓히기·이름 판단) |
| 상품·할인 행사 | 장볼 재료 상품·밀키트와 지금 가격·품절 |
| 요리 기록 | 요리 완료 이벤트로 상담 종료(`COMPLETED`) |
| 회원 | 선호 맛 |

## 5. 기술 포인트
- **중복 답 막기**: 한 상담에서 답이 동시에 생성되지 않도록 Redis `SET NX` + 요청 토큰으로 잠급니다. 분산 락 라이브러리 없이, 스트림이 완료·오류·끊김 어느 쪽으로 끝나도 토큰이 같을 때만 풉니다.
- **비용 통제**: 회원별 하루 30회입니다. 단어 차단은 AI를 부르지 않아 세지 않고, 첫 답 조각을 보내기 전에 실패하면 횟수를 돌려줍니다.
- **안전 장치 여러 겹**: 단어 차단(자해 → 금지어 → 프롬프트 탈취) → AI 의도(`OFF_TOPIC`·`BLOCKED`·`SELF_HARM`) → 건강 관련 말에 의사·약사 상담 안내 → 답 속 외부 링크 제거. 걸러진 말은 `filtered = true`로 저장해 다음 답의 이전 대화에서 뺍니다.
- **알레르기**: "○○ 알레르기", "○○ 못 먹어"를 재료 사전으로 넓혀(땅콩 → 땅콩버터, 새우 → 새우젓) 같은 상담의 모든 추천에서 뺍니다. "마 → 마늘"처럼 같은 계열이 아닌 이름은 설정으로 따로 막습니다.
- **AI 판단 위의 서버 안전망**: AI 의도를 그대로 믿지 않고, 음식 말·밀키트 말·맛 단어(앞뒤의 "안·말고·빼 줘")를 서버가 다시 봐서 의도와 조건을 보정합니다.
- **외부 장애 격리**: Redis 장애는 503 `CHAT_008`, 추천 후보 검색 실패는 카드 없이 일반 답으로 넘어갑니다.

## 6. 관련 문서
- 설계: [AI 상담 설계](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/chat.md) (안전 장치·의도 판단·알레르기 규칙 전체)
- API: [AI 상담 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/chat-api.md)
- 데이터: [ERD](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/erd.md) · [데이터 사전](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/data-dictionary.md)
