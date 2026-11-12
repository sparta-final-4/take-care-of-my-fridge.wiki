> 🍳 **만든 요리를 기록하면 쓴 재료가 냉장고에서 자동으로 빠지고, 후기를 남기면 AI가 레시피 팁으로 요약하는** 영역입니다. 요리 기록·후기 두 도메인을 묶어 설명합니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/cooking`, `domain/review` |
| 주요 테이블 | `cooking_logs`, `recipe_reviews` (`recipes.tip_summary`에 요약 저장) |
| 외부 연동 | OpenAI(후기 요약), ShedLock(요약 배치) |

---

## 1. 무엇을 하나요
- **요리 완료 기록**: 결과(성공·실패)와 메모를 남기면 레시피 재료만큼 냉장고에서 뺍니다.
- **마이 레시피**: 내가 만든 레시피를 레시피별로 묶어 보고, 요리 횟수·후기 작성 여부·가장 많이 만든 레시피 같은 통계를 봅니다.
- **레시피 요리 통계·인기 레시피**: 레시피마다 요리 횟수를 보여 주고, 최근 30일 요리한 회원 수로 인기 순위를 매깁니다.
- **후기**: 요리를 완료한 레시피에만 별점과 짧은 후기를 남깁니다(1회원 1레시피 1후기).
- **AI 후기 요약**: 후기가 쌓인 레시피는 AI가 핵심 팁(목표 120자)으로 요약해 레시피 상세에 보여 줍니다.

## 2. 핵심 흐름

### 요리 완료 → 냉장고 차감 → 상담 종료
```mermaid
sequenceDiagram
    actor U as 회원
    participant CK as 요리 기록
    participant CH as AI 상담
    participant F as 냉장고
    U->>CK: POST /cooking-logs
    CK->>CK: 레시피 존재 확인
    CK->>CH: 이을 상담 찾기 (트랜잭션 밖, 실패해도 진행)
    CK->>CK: 요리 기록 저장
    CK->>F: 재료 차감 (ingredientId 오름차순 잠금, FIFO)
    F-->>CK: 실제로 차감한 재료
    CK-->>U: 기록 + deductions
    CK--)CH: CookingCompletedEvent (커밋 뒤)
    CH->>CH: 상담 COMPLETED
```
- 기본 양념·직접 입력 재료(`ING_CUSTOM`)·밀키트(`ING_MEALKIT`)는 차감하지 않고, 냉장고에 없는 재료는 오류 없이 건너뜁니다.
- 상담 종료가 실패해도 요리 기록·재료 차감은 되돌리지 않습니다.

### 후기 요약 배치
매일 04:00(설정 `app.review-summary.cron`) 또는 관리자 실행으로 돕니다. 후기 5개 이상이고 요약이 없거나 오래된 레시피를 최대 100개 고르고, 레시피마다 최근 후기 50개로 요약합니다.

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| POST | `/api/cooking-logs` | 요리 완료 기록 (재료 차감) |
| GET · PATCH | `/api/cooking-logs`, `/api/cooking-logs/{cookingLogId}` | 기록 목록 · 결과·메모 수정 |
| GET | `/api/me/recipes` | 마이 레시피 + 통계 |
| GET | `/api/recipes/{recipeId}/cooking-stats` | 레시피 요리 통계 |
| GET | `/api/recipes/popular` | 인기 레시피 |
| GET · POST | `/api/reviews` | 후기 목록 · 작성 |
| PATCH · DELETE | `/api/reviews/{reviewId}` | 내 후기 수정·삭제 |
| POST | `/api/admin/review-summaries/run` | 관리자 요약 바로 실행 |

전체 요청·응답은 [요리 기록](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/cooking-api.md) · [후기](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/review-api.md) API 명세를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 냉장고 | 요리 완료 때 재료 차감 |
| AI 상담 | 추천받은 상담 잇기, 요리 완료 뒤 상담 종료 |
| 레시피 | 레시피 존재 확인, 팁 요약 저장 |
| 회원 | 후기 작성자 닉네임 |

## 5. 기술 포인트
- **교착 없는 다중 차감**: 여러 재료를 한 번에 빼므로 `ingredientId` 오름차순으로 비관적 락을 잡습니다.
- **되돌릴 수 없는 차감**: 기록 수정은 결과·메모만 바꾸고 재료 차감은 그대로 둡니다.
- **후기 중복 방지**: 서비스 검사(요리 완료 → 이미 쓴 후기) 위에 DB 유니크 제약(`uk_recipe_reviews_member_id_recipe_id`)을 두고, 동시 작성으로 걸려도 409로 바꿉니다.
- **요약 배치 보호**: ShedLock(`reviewSummary`)으로 한 번에 하나만 돌고, 관리자 실행은 20초만 하고 남은 레시피를 다음으로 넘깁니다. AI가 429면 멈추고, AI 호출은 트랜잭션 밖에서 합니다.
- **인기 순위 캐시**: 순위는 24시간 캐시하고, 이름·평점·후기 수는 요청마다 읽어 최신 값을 보여 줍니다.

## 6. 관련 문서
- 설계: [요리 기록](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/cooking.md) · [후기](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/review.md)
- API: [요리 기록](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/cooking-api.md) · [후기](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/review-api.md)
