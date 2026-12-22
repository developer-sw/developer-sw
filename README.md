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

- **서비스 운영** · 밴드 동아리의 합주실 예약 서비스를 개발해 AWS에서 운영하고 있습니다.
- **데이터 정합성** · 트랜잭션과 DB 제약조건으로 중복 처리를 막고, 실제 DB에서 동시 요청과 실패 상황을 테스트합니다.
- **팀 개발** · 프론트엔드와 백엔드 양쪽의 개발 경험을 살려 API 명세를 작성하고 팀원들과 오류 처리 기준을 맞춥니다.

---

## Featured Projects

### 🎸 [정음 | JEONGEUM](https://github.com/developer-sw/jeongeum-band-scheduler)

**밴드 동아리 합주실 예약·공연조 관리 서비스**  
`개인 주도 개발` · `Full-stack / Backend & Operations` · `2026.10 ~ Present`

- **운영** · 2026년 10월 29일 운영을 시작했고 11월 기준 가입자는 **30명 이상**입니다. 12월 4일 배포 전후에는 S3 암호화 백업을 별도 PostgreSQL에 복원해 검증했습니다.
- **동시성** · PostgreSQL 행 잠금과 고유 인덱스로 중복 예약을 막았습니다. 30명이 같은 시간대에 같은 악기를 예약하는 실험을 20회 반복한 결과, **매번 한 건만 확정**됐습니다.
- **성능** · 일괄 조회와 공유 잠금을 적용해 31일치 일정 조회의 **p95 응답 시간을 64.3% 단축**했습니다(동시 30명 합성 부하 기준, 792.5ms → 283.2ms).

[Live Service](https://bandjeongeum.studio/) · [예약 통합 테스트](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/backend/src/test/java/kr/jeongeum/scheduler/ReservationIntegrationTest.java) · [성능 비교](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/docs/portfolio/PERFORMANCE_FINAL_COMPARISON.md) · [운영 배포·복원 기록](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/docs/portfolio/PERFORMANCE_PRODUCTION_ROLLOUT.md)

### 🧪 [InvariantLab](https://github.com/developer-sw/invariantlab)

**AI로 예약 조건을 해석하고 테스트 규칙의 오류를 찾는 Java 검증 도구**  
`개인 프로젝트` · `Backend / Test Engineering` · `2026.11`

- **개발·배포** · [Google Firebase #BuildHybridAI 2026](https://devpost.com/software/invariantlab)에 개인으로 출품했습니다. 웹 앱은 Firebase Hosting에, Spring Boot API와 PostgreSQL은 Render에 배포했습니다.
- **규칙 검증** · 예약이 정확히 한 건 저장됐는지만 확인하던 테스트에 성공 응답 수, 잔여 수량, 예약 시간대와 예약자 검사를 추가했습니다. 합성 상태 256개 중 잘못 통과한 사례가 **63개에서 0개로** 줄었습니다.
- **오류 재현** · 동시 예약 요청 20건의 기록을 재생하면서 성공 응답의 사용자 ID만 바꿨습니다. 예약과 성공 응답이 각각 한 건이어도 **예약자 불일치**를 검출했습니다.

[Live Demo (로그인 불필요)](https://invariantlab-hybrid-spike.web.app/judge.html) · [워크벤치 (운영자용)](https://invariantlab-hybrid-spike.web.app/) · [시연 영상 (2분 17초)](https://www.youtube.com/watch?v=e_ZS0d_gxn8) · [실행 가이드](https://github.com/developer-sw/invariantlab/blob/main/README.ko.md) · [Java 검증 엔진](https://github.com/developer-sw/invariantlab/blob/main/backend/src/main/java/lab/invariant/engine/OracleEngine.java) · [실행 결과](https://github.com/developer-sw/invariantlab/blob/main/benchmarks/production-booking-20261130.json)

### 👔 [입을래? | Ippulrae](https://github.com/developer-sw/ippulrae-backend)

**AI 기반 명품 구매·활용 지원 서비스**  
`팀 프로젝트` · `Backend Developer (2인 중 1명)` · `2026.07 ~ 2026.08`

- **DB 변경 관리** · Flyway로 스키마 변경 이력을 관리하고 Testcontainers로 MySQL 통합 테스트 환경을 구축했습니다.
- **비동기 처리** · 구매 활용도 분석과 이미지 인식을 비동기로 처리하고, 멱등성 키와 입력 해시로 재시도에 따른 중복 실행을 막았습니다.

[Flyway·통합 테스트 커밋](https://github.com/developer-sw/ippulrae-backend/commit/430c6d6b81e946f9e56f75e160ed7f8ea9d304e3) · [공통 AI Job 구현 커밋](https://github.com/developer-sw/ippulrae-backend/commit/7d2d03fef8880c061b93c45045e3657a9e234d91)

---

## Additional Projects

### 📚 [Bookshop Spring Boot Migration](https://github.com/developer-sw/bookshop-springboot-migration)

`3인 팀 프로젝트` · `주문 처리 및 최종 통합` · `2026.11 ~ 2026.12`

도서 쇼핑몰을 Spring MVC에서 Spring Boot로 전환하며 주문 저장과 장바구니 정리를 한 트랜잭션으로 묶었습니다. [중복 주문 방지](https://github.com/developer-sw/bookshop-springboot-migration/blob/main/docs/order-submission.md) 로직을 구현하고 [Oracle 통합 테스트](https://github.com/developer-sw/bookshop-springboot-migration/blob/main/src/test/java/com/bookshop01/order/OracleOrderIT.java)로 롤백을 검증했습니다.

### 🌳 [GroundCheck Studio](https://github.com/developer-sw/groundcheck-studio)

`개인 프로젝트` · `2026 SVC Seoul AI 해커톤 본선` · `2026.12`

FastAPI와 PostGIS 기반 조경 설계 검토 도구를 개발했습니다. [합성 자료](https://github.com/developer-sw/groundcheck-studio/blob/main/fixtures/p1-landscape/README.md)에서 설계와 발주서 간 지주대 높이 차이(0.6m)를 탐지했습니다.

### 🚁 [VFR Flight Visualizer](https://github.com/developer-sw/vfr-flight-visualizer)

`개인 프로젝트` · `실사용자 요구사항 기반 개발·배포` · `2026.11`

CesiumJS로 헬리콥터 시계비행 경로를 조종석 시점에서 보여주는 [웹 서비스](https://vfr-flight-visualizer.vercel.app/)를 개발했습니다. 실제 비행계획을 [64분 7.8초 동안 연속 재생](https://github.com/developer-sw/vfr-flight-visualizer/blob/main/docs/release-1.0.md)해 검증했습니다.

### 🎓 [한서대학교 분실·습득물 관리 시스템](https://github.com/developer-sw/hanseo-lost-found-frontend)

`2인 캡스톤디자인` · `프론트엔드 전담` · `2026.10 ~ 2026.12`

React와 TypeScript로 학생·관리자 화면 **14개**를 구현하고 [REST API 41개](https://github.com/developer-sw/hanseo-lost-found-frontend/blob/main/docs/i10-api.md)를 연동했습니다. 승인된 신청에 취소 버튼이 남는 문제를 해결하고 [회귀 테스트](https://github.com/developer-sw/hanseo-lost-found-frontend/blob/main/tests/student-claim-conflict.test.mjs)를 작성했습니다.

---

## Tech Stack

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
  <img src="https://img.shields.io/badge/Oracle%20Database-F80000?style=flat-square" alt="Oracle Database"/>
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway"/>
</p>

### Testing

<p>
  <img src="https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5"/>
  <img src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Testcontainers"/>
  <img src="https://img.shields.io/badge/Vitest-729B1B?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
</p>

### Infrastructure & DevOps

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/AWS%20Lightsail-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Lightsail"/>
  <img src="https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="AWS S3"/>
</p>

### Frontend

<p>
  <img src="https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
</p>

---

## Experience & Activities

### 🦁 멋쟁이사자처럼 대학 13기 · 14기

- 중앙 해커톤에 두 차례 참여하며 프론트엔드에서 Java/Spring Boot 백엔드로 개발 경험을 넓혔습니다.

---

## Contact

- **Email** · [swjsoftware01@gmail.com](mailto:swjsoftware01@gmail.com)
