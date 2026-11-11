### 🏠 [Home](Home)

---

### 1. 🏛️ 아키텍처
* [1.1 시스템 구성도 상세](Architecture-System-Overview)
* [1.2 레이어 및 패키지 구조 규칙](Architecture-Package-Rules)
* [1.3 ERD 및 테이블 명세서](Architecture-ERD)

---

### 2. 🧩 핵심 도메인
* [2.1 회원 및 인증 (Security / Session)](Domain-Auth)
* [2.2 식재료 관리 (표준 사전 매핑 & 냉장고 인벤토리)](Domain-Fridge-Items)
* [2.3 레시피 및 실시간 재료 매칭 (QueryDSL & 매칭 알고리즘)](Domain-Recipes)
* [2.4 AI 상담봇 & RAG (Spring AI / SSE)](Domain-AI-Consultation)
* [2.5 검색 & 색인 엔진 (Elasticsearch / Nori)](Domain-Search-Elasticsearch)
* [2.6 밀키트 및 이커머스 연동](Domain-Mealkit-Order)

---

### 3. 🛠️ 기술적 고민 & 트러블슈팅
* [3.1 분산 락을 통한 동시성 제어 (Redisson)](Troubleshooting-Concurrency-Control)
* [3.2 조회 성능 최적화 (Redis Caching & DB 인덱스)](Troubleshooting-Query-Performance)
* [3.3 SSE 스트리밍 지연 및 비동기 스레드 풀 격리](Troubleshooting-SSE-Async)
* [3.4 대용량 데이터 배치 및 분산 큐 (Kafka)](Troubleshooting-Kafka-Batch)

---

### 4. 🚀 개발 환경 및 배포
* [4.1 로컬 개발 환경 셋업 & 환경변수](Environment-Local-Setup)
* [4.2 CI/CD 파이프라인 (GitHub Actions & AWS)](Deployment-CICD)
* [4.3 CloudFront 리버스 프록시 & CORS/CSRF 보안](Deployment-CloudFront-Security)

---

### 5. 🤝 협업 규칙
* [5.1 코드 컨벤션 (Java / Spring)](Collaboration-Code-Convention)
* [5.2 Git 브랜치 전략 & 커밋 컨벤션](Collaboration-Branch-Strategy)
* [5.3 PR 템플릿 및 AI 코드 리뷰 가이드](Collaboration-PR-Review-Rules)

---
* [🔙 README로 돌아가기](https://github.com/sparta-final-4/take-care-of-my-fridge)