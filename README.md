<div align="center">

<img src="./backend-banner(5).gif" alt="Backend Developer — Building reliable systems, from code to production" width="100%" />

<br>

**Java / Spring Boot Backend Developer**

실제 사용자의 문제를 해결하며  
**데이터 정합성, 검증 가능한 설계, 안정적인 운영**을 지향합니다.

`Java` `Spring Boot` `PostgreSQL` `MySQL` `Docker` `AWS`

</div>

---

## About Me

- **실서비스 개발·운영:** 실제 동아리 회원이 사용하는 예약 서비스를 개발하고 AWS 환경에서 운영·유지보수하고 있습니다.
- **데이터 정합성:** 트랜잭션, 행 잠금, DB 제약조건과 멱등성으로 예약·주문·비동기 작업의 일관성을 다루었습니다.
- **검증과 복구:** 실제 DB 통합 테스트, 동시성·실패 시나리오 검증, GitHub Actions CI, 암호화 백업 및 독립 복원을 경험했습니다.
- **팀 개발:** 프론트엔드 경험을 바탕으로 Java / Spring Boot 백엔드 개발 역량을 확장하고, PR과 API 계약을 통해 협업합니다.

---

## Featured Projects

### 🎸 [정음 | JEONGEUM](https://github.com/developer-sw/jeongeum-band-scheduler)

**실제 밴드 동아리가 사용하는 합주실 예약·공연조 관리 서비스**  
`개인 주도 개발` · `Full-stack / Backend & Operations` · `2026.10 ~ Present`

- **실제 운영:** 2026년 10월 29일부터 공개 운영 · 가입자 **30명 이상**(2026년 11월 기록 기준)
- **동시성 제어:** 개인·공연조 간 예약 충돌과 일일 이용 한도 경쟁을 PostgreSQL 행 잠금, DB 제약조건, 한도 원장으로 제어
- **트랜잭션:** 예약 변경·교환 시 원본 이력을 보존하고, 점유·한도·상태를 하나의 트랜잭션으로 처리하여 실패 시 롤백
- **운영·복구:** AWS Lightsail, Docker Compose, HTTPS 환경 운영 및 S3 암호화 DB 백업·별도 PostgreSQL 복원 검증

**검증 기록:** 2026-11-15 기록 기준 Backend **406건**, Frontend **441건** 테스트 통과 및 **39개 테이블·29개 시퀀스** 독립 복원 대조. [당시 CI](https://github.com/developer-sw/jeongeum-band-scheduler/actions/runs/43561431440) · [2026-12-01 CI 7개 작업 성공](https://github.com/developer-sw/jeongeum-band-scheduler/actions/runs/46671174956) · [2026-12-02 운영 이미지 발행 성공](https://github.com/developer-sw/jeongeum-band-scheduler/actions/runs/46679950406)

**Tech:** `Java 21` `Spring Boot` `Spring JDBC` `PostgreSQL` `Flyway` `Testcontainers` `Next.js` `Docker` `AWS`

[Live Service](https://bandjeongeum.studio/) · [Repository](https://github.com/developer-sw/jeongeum-band-scheduler) · [예약 통합 테스트](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/backend/src/test/java/kr/jeongeum/scheduler/ReservationIntegrationTest.java) · [백업·복원 설계](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/docs/OPERATIONAL_DATABASE_BACKUPS.md)

### 🧪 [InvariantLab](https://github.com/developer-sw/invariantlab)

**AI가 제안한 테스트 규칙의 정확성을 독립적으로 검증하는 백엔드 테스트 도구**  
`개인 프로젝트` · `Backend / Test Engineering` · `2026.11`

- **문제:** 동시 요청의 성공 건수만 검사하면 실제로 저장된 사용자와 성공 응답을 받은 사용자가 다른 오류를 놓칠 수 있음
- **검증 설계:** Firebase AI Logic의 의도 추출, 사람의 정책 승인, Java DSL 컴파일과 독립적인 유한 상태 검증 엔진으로 테스트 규칙의 반례 탐지
- **실제 DB 검증:** PostgreSQL 동시 예약·가상 포인트 차감 시나리오에서 커밋 결과, 성공 응답, 멱등성 및 롤백을 대조
- **실증:** 제한된 합성 상태 **256개**에서 승인된 규칙의 오승인·오거부 0건, 동시 예약 **20개 요청** 중 실제 커밋 및 성공 응답 각 1건과 사용자 일치 확인. 인위적 응답 오류 재생은 FAIL 판정

**실험 기록:** 2026-11-30, 8종 합성 입력에 대한 54회 비교에서 과제 기대 결과 일치율 **4/27(14.8%) → 19/27(70.4%)**. 이는 기존 전체 명세 생성과 의도 추출·Java 컴파일 방식의 제한된 비교이며 범용 AI 정확도나 상용 도구 대비 우위를 의미하지 않습니다.

**Tech:** `Java 21` `Spring Boot` `PostgreSQL` `Spring JDBC` `Firebase AI Logic` `TypeScript` `Docker` `Render`

[Repository](https://github.com/developer-sw/invariantlab) · [한국어 안내](https://github.com/developer-sw/invariantlab/blob/main/README.ko.md) · [Java 검증 엔진](https://github.com/developer-sw/invariantlab/blob/main/backend/src/main/java/lab/invariant/engine/OracleEngine.java) · [실험 보고서](https://github.com/developer-sw/invariantlab/blob/main/benchmarks/INTENT_STUDY.md) · [실행 증빙](https://github.com/developer-sw/invariantlab/blob/main/benchmarks/production-booking-20261130.json)

### 👔 [입을래? | Ippulrae](https://github.com/developer-sw/ippulrae-backend)

**AI 기반 명품 구매·활용 지원 서비스**  
`팀 프로젝트` · `Backend Developer (2인 중 1명)` · `2026.07 ~ 2026.08`

- **담당 영역:** 백엔드 초기 환경, DB 변경 관리, 구매 활용성 분석, 공통 비동기 AI Job, 이미지 분석 파이프라인
- **DB 변경 관리:** Flyway **V1~V21** 및 Testcontainers 기반 실제 MySQL 통합 테스트 환경 구축
- **AI 처리 설계:** 결정적 점수 계산은 Rule-Based 로직으로 처리하고 OpenAI API는 자연어 설명에 활용
- **비동기 처리:** 외부 AI 호출을 Job으로 분리하고 멱등성 키, 입력 해시, 상태 조회 및 실패 처리 설계

**기여 근거:** 팀 원본 저장소의 [PR #21 — Flyway·통합 테스트](https://github.com/pro660/Hackathon_BE/pull/21) · [PR #36 — 공통 비동기 AI Job](https://github.com/pro660/Hackathon_BE/pull/36)

**Tech:** `Java 21` `Spring Boot` `JPA` `MySQL` `Flyway` `Testcontainers` `Docker` `OpenAI API`

[Repository](https://github.com/developer-sw/ippulrae-backend) · [Original Team Repository](https://github.com/pro660/Hackathon_BE)

---

## Additional Projects

### 🚁 [VFR Flight Visualizer](https://github.com/developer-sw/vfr-flight-visualizer)

**헬리콥터 시계비행 계획을 실제 3D 지형에서 조종석 시점으로 재생하는 웹 서비스**  
`개인 프로젝트` · `실사용자 요구사항 기반 개발·배포` · `2026.11`

- KML·NAV LOG 가져오기, 경로 보간, EGM96 고도 변환, 재생 상태 동기화 및 지도 장애 복구 구현
- Vitest **151/151** 통과 및 실제 사용자 계획 **64분 7.8초** 연속 재생 검증(2026년 11월 릴리스 기록)
- **Tech:** `React` `TypeScript` `Vite` `CesiumJS` `Vitest` `Playwright` `Vercel`

[Live Service](https://vfr-flight-visualizer.vercel.app/) · [Repository](https://github.com/developer-sw/vfr-flight-visualizer) · [릴리스 검증](https://github.com/developer-sw/vfr-flight-visualizer/blob/main/docs/release-1.0.md)

### 📚 [Bookshop Spring Boot Migration](https://github.com/developer-sw/bookshop-springboot-migration)

**교과 팀 실습 · 레거시 웹 애플리케이션 현대화**  
`2026.11 ~ 2026.12` · `공개 저장소`

Spring MVC/JSP/MyBatis 기반 도서 쇼핑몰을 Spring Boot로 전환하는 팀 실습에서 주문 처리와 최종 통합을 담당했습니다. 주문·장바구니 트랜잭션, 롤백, 중복 주문 및 소유권 검증을 개선하고 실제 Oracle 환경에서 통합 검증을 수행했습니다.

**Tech:** `Java 21` `Spring Boot` `MyBatis` `Oracle Database` `JSP` `Maven`

---

## Tech Stack

실제 프로젝트에서 활용한 기술입니다. 백엔드·데이터베이스·검증·운영 기술을 중심으로 정리했습니다.

### Backend
<p>
  <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security"/>
  <img src="https://img.shields.io/badge/Spring%20JDBC-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring JDBC"/>
  <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square" alt="JPA"/>
  <img src="https://img.shields.io/badge/MyBatis-BA1A1A?style=flat-square" alt="MyBatis"/>
</p>

### Database & Migration
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway"/>
  <img src="https://img.shields.io/badge/Oracle%20Database-F80000?style=flat-square" alt="Oracle Database"/>
</p>

### Testing
<p>
  <img src="https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5"/>
  <img src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Testcontainers"/>
  <img src="https://img.shields.io/badge/Vitest-729B1B?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
  <img src="https://img.shields.io/badge/Playwright%20Core-2EAD33?style=flat-square" alt="Playwright Core"/>
</p>

### Infrastructure & DevOps
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/AWS%20Lightsail-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Lightsail"/>
  <img src="https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="AWS S3"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/>
  <img src="https://img.shields.io/badge/AWS%20CloudWatch-FF4F8B?style=flat-square" alt="AWS CloudWatch"/>
  <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=white" alt="Render"/>
  <img src="https://img.shields.io/badge/Firebase%20Hosting-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase Hosting"/>
</p>

### Tools & Integration
<p>
  <img src="https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white" alt="Gradle"/>
  <img src="https://img.shields.io/badge/Swagger%20%2F%20OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger / OpenAPI"/>
  <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API"/>
  <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint"/>
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven"/>
  <img src="https://img.shields.io/badge/Firebase%20AI%20Logic-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase AI Logic"/>
</p>

### Frontend
<p>
  <img src="https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
</p>

### 3D & Geospatial
<p>
  <img src="https://img.shields.io/badge/CesiumJS-6CADDF?style=flat-square" alt="CesiumJS"/>
  <img src="https://img.shields.io/badge/Cesium%20ion-4B8BBE?style=flat-square" alt="Cesium ion"/>
  <img src="https://img.shields.io/badge/EGM96-526B7A?style=flat-square" alt="EGM96"/>
</p>

---

## Experience & Activities

### 🦁 멋쟁이사자처럼 대학 13기 · 14기

- 멋쟁이사자처럼 대학 13기, 14기 중앙 해커톤 참여
- 프론트엔드 개발 경험을 쌓은 후 Java / Spring Boot 중심의 백엔드 개발로 역량 확장
- 팀 프로젝트에서 프론트엔드·백엔드·디자인 직군과 협업
- REST API, 관계형 데이터베이스, 서비스 개발 과정 경험

---

## Contact

- **Email:** [swjsoftware01@gmail.com](mailto:swjsoftware01@gmail.com)
