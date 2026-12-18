### 박현기

데이터 파이프라인과 데이터베이스를 직접 설계하고, 성능을 측정해 온 개발자입니다.
금융 데이터가 모이고, 쌓이고, 검증되는 시스템에 관심이 있습니다.

서강대학교 중국문화 전공, 컴퓨터공학 복수전공 (2027년 2월 졸업 예정)

#### 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [실시간 리스크 관리 시스템](https://github.com/Runphg/High-Frequency-Trading-System) | 주식 시세가 들어올 때마다 10만 개 시나리오로 하루 99% VaR를 계산해 MySQL에 기록 | Kafka, C++, OpenMP, MySQL, Docker |
| [주식 체결 서버](https://github.com/Runphg/stock-trading-server) | 여러 클라이언트의 동시 주문을 처리하는 서버를 select 기반과 스레드 풀 두 방식으로 구현 | C, 소켓, pthread |
| [편의점 체인 데이터베이스](https://github.com/Runphg/convenience-store-db) | 테이블 8개 설계(BCNF, CHECK 제약)와 운영 질문 7가지를 조회하는 CLI | MySQL, SQL, C++ |
| [중국어 키보드 글자 빈도 분석](https://github.com/Runphg/chinese-keyboard-corpus) | 뉴스와 SNS 글을 모아 키보드 배열 설계에 쓸 글자 빈도 분석 | Python, Selenium |

#### 연구

- **RocksDB 읽기 지연 분석** (학부연구생, 2025.07 - 2026.02)
  정리 작업과 조회가 같은 디스크를 두고 부딪히는 원인을 찾고, 블록 캐시와 블룸 필터로 읽기 처리량 2.45배, 평균 조회 시간 55% 감소. KSC 2025 제1저자.
- **BucketLSM** (IEEE/ACM CCGrid 2026 공저, Best Student Paper 후보)
  LSM 기반 키값 저장소 연구에서 실험, 결과 시각화, 논문 일부 작성 담당.

#### 그 밖에

- 교육용 운영체제 Pintos 구현 (시스템 콜, 스레드 스케줄링, 가상 메모리, 최종 테스트 109개 통과)
- 반려견 표정 분석 웹 서비스: 웹 화면, GPT API 연동, 배포 담당. 학회 데이터 분석 경진대회 종합 1위
- 신한금융그룹 빅데이터 해커톤 증권부문 결선

#### 기술

- 언어: Python, C/C++, SQL
- 데이터: MySQL, Kafka, RocksDB, Selenium
- 인프라: Linux, Docker Compose, AWS

#### 자격

정보처리기사, SQLD, ADsP, OPIc IH
