> 🔔 **회원이 사이트를 쓰는 동안 자기에게 온 알림(예: 번개 드롭 시작)을 종 아이콘에서 실시간으로 받는** 알림 도메인입니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/notification` |
| 주요 테이블 | `notifications` |
| 외부 연동 | Kafka `notification-requested` 수신(+ DLT), Redis Pub/Sub `notification:push`, SSE |

---

## 1. 무엇을 하나요
- **알림 저장**: 다른 도메인이 보낸 알림 요청 하나를 안 읽은 알림 하나로 저장합니다. 보낸 도메인을 보지 않으므로 새 도메인이 알림을 보내도 이 도메인은 바뀌지 않습니다.
- **실시간 신호**: 새 알림이 저장되면 열려 있는 화면에 SSE로 신호를 보내 종 아이콘을 갱신합니다.
- **목록·안 읽은 수**: 최신순 5개씩 "더 보기"로 이어 받고, 안 읽은 수는 따로 셉니다.
- **읽음·지우기**: 종을 열면 받은 알림까지 한 번에 읽음, 하나 지우기·모두 지우기를 제공합니다.
- **알림 이동**: 알림을 누르면 `linkUrl`(예: `/products/{상품 ID}`)로 이동합니다.

## 2. 핵심 흐름

### 저장 → 여러 서버에 실시간 신호
```mermaid
sequenceDiagram
    participant K as Kafka
    participant A as 저장 서버
    participant R as Redis
    participant B as SSE 연결 서버
    actor U as 화면
    U->>B: GET /api/notifications/stream (연결 유지)
    K->>A: notification-requested (소비 그룹 notification)
    A->>A: 알림 저장 (회원 + 중복 방지 키 UNIQUE)
    A->>R: PUBLISH notification:push (회원 ID)
    R->>B: 모든 서버가 구독
    B->>U: refresh 신호 (내용 없음)
    U->>B: 안 읽은 수 · 목록 다시 조회
```
- 신호에는 알림 내용이 없고, 화면이 다시 조회합니다. 신호를 놓쳐도 다음 조회 때 알림이 보입니다.
- 저장 실패는 1초 간격 두 번 재시도 뒤 `notification-requested.DLT`로 보냅니다. 중복 방지 키 위반은 건너뜁니다.

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/notifications/stream` | SSE 연결 |
| GET | `/api/notifications` | 내 알림 목록 (`beforeId`로 더 보기) |
| GET | `/api/notifications/unread-count` | 안 읽은 알림 수 |
| PATCH | `/api/notifications/read-all` | 받은 알림까지 전부 읽음 |
| DELETE | `/api/notifications/{notificationId}` · `/api/notifications` | 하나 지우기 · 모두 지우기 |

전체 요청·응답은 [알림 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/notification-api.md)를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 할인 행사 | 번개 드롭 시작 알림 요청 (지금 유일한 발신 도메인) |
| 회원 | 받는 회원 (로그인 정보에서만 읽음) |

## 5. 기술 포인트
- **Kafka로 느슨하게 연결**: 알림을 보내는 도메인은 메시지만 발행하고, 알림 저장 실패가 행사 시작 같은 원래 작업에 영향을 주지 않습니다. 메시지 키를 회원 ID로 둬 한 회원의 알림은 순서대로 처리됩니다.
- **중복 저장 방지**: `(member_id, dedupe_key)` 유니크 제약으로 같은 알림은 한 번만 저장합니다. 지운 알림도 키를 가지고 있어 같은 요청이 다시 와도 되살아나지 않습니다.
- **서버 여러 대의 SSE**: SSE 연결은 서버마다 따로라, 저장한 서버가 Redis Pub/Sub으로 알리고 그 회원의 연결이 있는 서버만 신호를 보냅니다. Redis가 없어도 서버는 뜨고, 구독만 5초마다 다시 시도합니다.
- **밀리지 않는 페이지**: "더 보기"는 offset이 아니라 마지막 알림 ID(`beforeId`) 기준이라 그사이 새 알림이 와도 겹치거나 빠지지 않습니다.
- **읽음 기준 ID**: 전부 읽음은 화면이 받은 가장 최신 ID 이하만 바꿔, 그 뒤에 도착한 알림은 안 읽음으로 남깁니다.
- **소프트 삭제**: 지우기는 행을 남기고 지운 시각만 채웁니다.

## 6. 관련 문서
- 설계: [알림 설계](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/notification.md)
- API: [알림 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/notification-api.md)
- 함께 보기: [할인 프로모션](Sale-Event)
