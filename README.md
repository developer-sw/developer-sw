<div align="center">

<img src="./backend-banner(5).gif" alt="Backend Developer — Building reliable systems, from code to production" width="100%" />

**Java와 Spring Boot로 백엔드를 개발하는 정승원입니다.**  
동시 예약과 주문 재전송 상황에서 사용자가 받은 응답과 실제 저장 결과가 일치하는지 검증합니다.

<p>
  <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Oracle%20Database-F80000?style=flat-square" alt="Oracle Database"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/AWS%20Lightsail-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Lightsail"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</p>

</div>

## 🎸 [정음](https://github.com/developer-sw/jeongeum-band-scheduler) · 동아리 합주실 예약 서비스

**[서비스 열기](https://bandjeongeum.studio/)** · 개인 주도 개발 · 2026년 10월 29일 운영 시작 · 11월 기준 가입자 30명 이상

개인은 악기별로 합주실을 공유하고, 공연조는 방 전체를 예약합니다. 두 예약 방식을 함께 지원하는 서비스를 Spring Boot와 Next.js로 개발해 AWS에서 운영하고 있습니다.

- **예약 충돌** · PostgreSQL 행 잠금과 부분 고유 인덱스로 중복 점유를 막았습니다. 30명이 같은 시간대에 같은 악기를 예약하는 [동시 요청 실험을 20회 반복](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/docs/portfolio/RESERVATION_CONCURRENCY_VERIFICATION.md)해 매번 한 건만 확정되고 이용 한도도 한 번만 차감되는지 확인했습니다.
- **일정 조회** · 날짜별 준비 상태와 공연조 정보를 일괄 조회하고, 이미 개방된 일정은 [공유 잠금으로 조회](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/backend/src/main/java/kr/jeongeum/scheduler/reservation/service/ScheduleService.java)하도록 바꿨습니다.

같은 호스트에서 합성 데이터로 **30명이 동시에 31일치 일정을 조회하는 상황**을 재현했습니다. [측정 방법과 전체 결과](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/docs/portfolio/PERFORMANCE_FINAL_COMPARISON.md)

| 지표 | 개선 전 | 개선 후 | 변화 |
| --- | ---: | ---: | ---: |
| 응답 시간 p95 | 792.5 ms | 283.2 ms | **64.3% 감소** |
| 요청당 SQL 실행 횟수 | 180.13회 | 24회 | **86.7% 감소** |
| 초당 처리 요청 수 | 69.2건 | 184.5건 | **166.6% 증가** |

2026년 12월 4일, 개선한 백엔드를 운영 서버에 배포했습니다. 배포 전후에 만든 S3 암호화 백업을 별도 PostgreSQL에 복원해 예약 데이터의 무결성을 확인했습니다.

[예약 통합 테스트](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/backend/src/test/java/kr/jeongeum/scheduler/ReservationIntegrationTest.java) · [CI 실행 결과](https://github.com/developer-sw/jeongeum-band-scheduler/actions/runs/47060718522) · [운영 배포 및 복원 기록](https://github.com/developer-sw/jeongeum-band-scheduler/blob/main/docs/portfolio/PERFORMANCE_PRODUCTION_ROLLOUT.md)

## 백엔드 프로젝트

### [Bookshop](https://github.com/developer-sw/bookshop-springboot-migration) · Spring MVC에서 Spring Boot로 전환

**3인 팀 · 주문 처리 및 최종 통합** · 2026.11 – 2026.12 · `MyBatis` `Oracle` `JSP`

교재 기반 도서 쇼핑몰에서 주문 저장과 장바구니 정리를 한 트랜잭션으로 묶었습니다. 같은 주문서를 동시에 두 번 제출한 뒤 재전송해도 **주문 한 건**만 저장됐습니다. 두 번째 상품 저장에 실패한 경우에는 주문 저장이 롤백되고 장바구니 두 항목이 그대로 남는지 Oracle에서 검증했습니다.

[주문 처리 전후 비교](https://github.com/developer-sw/bookshop-springboot-migration/blob/main/docs/order-submission.md) · [Oracle 통합 테스트](https://github.com/developer-sw/bookshop-springboot-migration/blob/main/src/test/java/com/bookshop01/order/OracleOrderIT.java) · [팀 통합 PR](https://github.com/developer-sw/bookshop-springboot-migration/pull/3)

### [입을래?](https://github.com/developer-sw/ippulrae-backend) · 구매 전 활용도 분석과 이미지 인식

**멋쟁이사자처럼 중앙해커톤 · 백엔드 2인 중 한 명** · 2026.07 – 2026.08 · `JPA` `MySQL` `Flyway`

구매 활용도는 규칙으로 계산하고 OpenAI API로 그 이유를 설명하도록 구현했습니다. 외부 AI 호출은 비동기 작업으로 분리했습니다. 사용자가 같은 멱등성 키로 재시도하면 입력 해시를 비교해 요청 내용이 같을 때만 기존 작업을 반환합니다.

[Flyway 도입 및 Testcontainers 통합 테스트](https://github.com/developer-sw/ippulrae-backend/commit/430c6d6b81e946f9e56f75e160ed7f8ea9d304e3) · [공통 비동기 AI 작업 구현](https://github.com/developer-sw/ippulrae-backend/commit/7d2d03fef8880c061b93c45045e3657a9e234d91)

### [InvariantLab](https://github.com/developer-sw/invariantlab) · AI가 제안한 테스트 규칙 검증

**개인 프로젝트** · 2026.11 · `Java` `PostgreSQL` `Firebase AI Logic`

예약이 한 건만 저장돼도 **성공 응답을 받은 사람과 실제 예약자가 다를 수 있습니다.** 이 오류를 잡기 위해 사람이 승인한 정책과 AI가 제안한 규칙을 256개 합성 상태에서 비교했습니다. 동시 요청 20건의 결과를 재생하며 응답 대상만 바꾸자 검증 결과가 통과에서 실패로 바뀌었습니다.

[한국어 소개](https://github.com/developer-sw/invariantlab/blob/main/README.ko.md) · [Java 검증 엔진](https://github.com/developer-sw/invariantlab/blob/main/backend/src/main/java/lab/invariant/engine/OracleEngine.java) · [실행 결과와 오류 재현](https://github.com/developer-sw/invariantlab/blob/main/benchmarks/production-booking-20261130.json) · [비교 실험](https://github.com/developer-sw/invariantlab/blob/main/benchmarks/INTENT_STUDY.md)

## 다른 프로젝트

- **[GroundCheck Studio](https://github.com/developer-sw/groundcheck-studio)** · 2026 SVC Seoul AI 해커톤 본선 · 개인 개발  
  FastAPI와 PostGIS로 조경 설계 변경이 발주·준공 문서에 미치는 영향을 추적하는 프로토타입을 만들었습니다. [합성 자료](https://github.com/developer-sw/groundcheck-studio/blob/main/fixtures/p1-landscape/README.md)에서 승인된 지주대 높이(1.2m)와 발주서 수치(1.8m)의 차이를 찾아 원문을 연결했습니다.
- **[한서대학교 분실·습득물 관리 시스템](https://github.com/developer-sw/hanseo-lost-found-frontend)** · 2인 캡스톤 · 프론트엔드 전담  
  React와 TypeScript로 학생 10개·관리자 4개 화면에 [REST API 41개](https://github.com/developer-sw/hanseo-lost-found-frontend/blob/main/docs/i10-api.md)를 연동했습니다. 관리자가 이미 승인한 신청에 취소 버튼이 남는 문제를 해결하고 [회귀 테스트](https://github.com/developer-sw/hanseo-lost-found-frontend/blob/main/tests/student-claim-conflict.test.mjs)를 작성했습니다.
- **[VFR Flight Visualizer](https://github.com/developer-sw/vfr-flight-visualizer)** · 개인 개발 · [서비스 열기](https://vfr-flight-visualizer.vercel.app/)  
  헬리콥터 비행계획 발표를 위해 CesiumJS로 실제 지형 위의 조종석 시점을 구현했습니다. 사용자 비행계획을 [64분 7.8초 동안 연속 재생](https://github.com/developer-sw/vfr-flight-visualizer/blob/main/docs/release-1.0.md)하며 15개 지점을 순서대로 통과하는지 검증했습니다.

---

**멋쟁이사자처럼 대학 13기 · 14기** · 중앙해커톤 프론트엔드·백엔드 참여  
[swjsoftware01@gmail.com](mailto:swjsoftware01@gmail.com)
