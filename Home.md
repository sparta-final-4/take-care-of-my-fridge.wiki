# 🥦 냉장고를 부탁해 (take-care-of-my-fridge) Wiki

> **"냉장고 속 재료 관리부터 실시간 맞춤 레시피 추천, AI 챗봇 상담까지 아우르는 스마트 푸드 플랫폼"**

본 공간은 `take-care-of-my-fridge` 프로젝트의 아키텍처, 도메인 비즈니스 로직, 기술적 의사결정(ADR), 트러블슈팅 및 협업 규칙을 정리한 개발 위키입니다.

---

## 🛠️ Tech Stack Overview

| 분류 | 기술 스택 |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3.x, Spring Data JPA, QueryDSL, Spring AI |
| **Data & Cache** | MySQL 8.x, Redis (Redisson, StringRedisTemplate), Elasticsearch (Nori) |
| **Messaging** | Apache Kafka |
| **Frontend** | Next.js, TypeScript, TanStack Query |
| **Infra & DevOps** | AWS (EC2, CloudFront, RDS, ALB), Docker, GitHub Actions |

---

## 📌 주요 리소스
* **GitHub Repository**: [sparta-final-4/take-care-of-my-fridge](https://github.com/sparta-final-4/take-care-of-my-fridge)
* **Dev 환경 도메인**: `https://dev.imhungry.click`

---

> 💡 **탐색 안내**: 각 도메인별 기능 명세, 기술적 의사결정(ADR), 트러블슈팅 및 인프라 문서는 **오른쪽 사이드바 메뉴**를 통해 바로 이동하실 수 있습니다.