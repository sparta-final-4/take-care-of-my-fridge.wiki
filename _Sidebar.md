### 🏠 [Home](Home)

---

### 1. 🏛️ 아키텍처
* [1.1 전체 시스템 구성도](Architecture-System-Overview)
* [1.2 레이어 및 패키지 구조 규칙](Architecture-Package-Rules)
* [1.3 ERD 및 데이터 모델링](Architecture-ERD)

---

### 2. 🧩 핵심 도메인
#### 2.1 회원 및 인증 (Auth)
* [개요 및 API 명세](Domain-Auth)

#### 2.2 식재료 & 냉장고 (Fridge)
* [개요 및 API 명세](Domain-Fridge)
* [💡 결정: 표준 식재료 매핑에 Nori 분석기 도입](ADR-Fridge-Nori-Mapping)
* [🛠️ 해결: 대량 식재료 벌크 등록 시 성능 개선](TS-Fridge-Bulk-Insert)

#### 2.3 레시피 & 재료 매칭 (Recipe)
* [개요 및 매칭 로직](Domain-Recipe)
* [💡 결정: 인기 레시피 랭킹 Redis 캐싱 전략](ADR-Recipe-Redis-Cache)
* [💡 결정: 실시간 재료 매칭 DB 쿼리 vs 메모리 연산](ADR-Recipe-Matching-Algorithm)

#### 2.4 AI 상담봇 & RAG (AI & Chat)
* [개요 및 스트리밍 흐름](Domain-AI-Consultation)
* [💡 결정: WebSocket 대신 SSE 단방향 채택](ADR-AI-SSE-Selection)
* [🛠️ 해결: SSE 비동기 스트리밍 시 스레드 풀 고갈 방지](TS-AI-SSE-Scheduler)

#### 2.5 주문 & 밀키트 (Order)
* [개요 및 주문 흐름](Domain-Order)
* [💡 결정: 재고 차감 및 배치에 Redisson 분산 락 채택](ADR-Order-Redisson-Lock)
* [🛠️ 해결: 리뷰 요약 배치 시 동시성 충돌 해결](TS-Order-Batch-Concurrency)

---

### 3. 🌐 전역 인프라 & 공통 고민
* [🛠️ 해결: CloudFront 역방향 프록시 및 CSRF 쿠키 유실](TS-Infra-CloudFront-CSRF)
* [🛠️ 해결: Docker Compose 환경 간 네트워크/DNS 이슈](TS-Infra-Docker-Network)
* [💡 결정: GitHub Flow 브랜치 전략 및 Claude PR 봇 도입](ADR-Infra-CI-Review-Bot)

---

### 4. 🚀 개발 환경 & 배포
* [로컬 개발 환경 셋업 가이드](Environment-Local-Setup)
* [CI/CD 파이프라인 (GitHub Actions & AWS)](Deployment-CICD)

---

### 5. 🤝 협업 규칙
* [코드 컨벤션 (Java / Spring Boot)](Collaboration-Code-Convention)
* [Git 커밋 컨벤션 & 브랜치 전략](Collaboration-Branch-Strategy)
* [PR 템플릿 및 리뷰 규칙](Collaboration-PR-Rules)

---
* [🔙 Repository로 돌아가기](https://github.com/sparta-final-4/take-care-of-my-fridge)