### 🏠 [Home (전체 목차)](Home)

---

### 1. 🏛️ 아키텍처
* [시스템 구성도 상세](Architecture-System-Overview)
* [레이어/패키지 규칙](Architecture-Package-Rules)
* [ERD & 테이블 설명](Architecture-ERD)

---

### 2. 🧩 도메인
#### 회원/인증 (Auth)
* [개요 및 API 명세](Domain-Auth)

#### 냉장고 (Fridge)
* [개요 및 API 명세](Domain-Fridge)
* [💡 결정: 표준 식재료 매핑에 Nori 분석기 도입](ADR-Fridge-Nori-Mapping)
* [🛠️ 해결: 대량 식재료 벌크 등록 시 성능 개선](TS-Fridge-Bulk-Insert)

#### 레시피 & 재료 매칭 (Recipe)
* [개요 및 매칭 로직](Domain-Recipe)
* [💡 결정: 인기 레시피 랭킹 Redis 캐싱 전략](ADR-Recipe-Redis-Cache)
* [💡 결정: 실시간 재료 매칭 DB 쿼리 vs 메모리 연산](ADR-Recipe-Matching-Algorithm)

#### AI 상담봇 & RAG (AI & Chat)
* [개요 및 스트리밍 흐름](Domain-AI-Consultation)
* [💡 결정: WebSocket 대신 SSE 단방향 채택](ADR-AI-SSE-Selection)
* [🛠️ 해결: SSE 비동기 스트리밍 시 스레드 풀 고갈 방지](TS-AI-SSE-Scheduler)

#### 주문 & 밀키트 (Order)
* [개요 및 주문 흐름](Domain-Order)
* [💡 결정: 재고 차감 및 배치에 Redisson 분산 락 채택](ADR-Order-Redisson-Lock)
* [🛠️ 해결: 리뷰 요약 배치 시 동시성 충돌 해결](TS-Order-Batch-Concurrency)

---

### 3. 🔍 기술적 고민 (트러블슈팅)
* [동시성 제어](Tech-Concurrency-Control)
* [조회 성능 개선 (인덱스/캐시)](Tech-Query-Performance)
* [🛠️ 해결: CloudFront 역방향 프록시 및 CSRF 쿠키 유실](TS-Infra-CloudFront-CSRF)
* [🛠️ 해결: Docker Compose 환경 간 네트워크/DNS 이슈](TS-Infra-Docker-Network)
* [💡 결정: GitHub Flow 브랜치 전략 및 Claude PR 봇 도입](ADR-Infra-CI-Review-Bot)

---

### 4. 🚀 개발 환경 & 배포
* [로컬 실행 상세 / 환경변수](Environment-Local-Setup)
* [CI/CD 파이프라인 상세](Deployment-CICD)

---

### 5. 🤝 협업 규칙
* [코드 컨벤션](Collaboration-Code-Convention)
* [커밋/브랜치 전략](Collaboration-Branch-Strategy)
* [PR/리뷰 규칙](Collaboration-PR-Rules)

---
* [🔙 README로 돌아가기](https://github.com/sparta-final-4/take-care-of-my-fridge)
