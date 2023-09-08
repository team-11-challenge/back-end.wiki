## 현재 DB 상태 파악

2만명이 한 개의 강의의 수강신청을 하는 테스트를 하였습니다.
<img width="1000" src="https://github.com/team-11-challenge/back-end/assets/95194606/77bab288-3955-4798-8312-72cd28470f72">
<img width="1000" src="https://github.com/team-11-challenge/back-end/assets/95194606/34b11861-2c05-419c-bd16-a533e4b7e1f8">

각 지표를 분석하였습니다.

- BinLogDiskUsage → 0.1% 미만이라 안정적
- BurstBalance → 99% 미만으로 떨어지지 않음으로 안정적
- CPUCreditBalance → 대부분 280대의 지표를 보이고 있어서 안정적
- CPUCreditUsage → CPU 사용률이 0.5%라 안정적
- CPUUtilization → 대체로 3%의 사용률을 가지고 있어 안정적
- DatabaseConnections → 30% 정도로 안정적
- DiskQueueDepth → 0.002개로 안정적
- EBSByteBalance → 100%의 성능을 가지고 있어서 안정적
- EBSIOBalance → 100%의 지표를 보여주고 있어 안정적
- FreeableMemory → 대부분 120MB를 넘지 않아 안정적

가장 트래픽이 많이 몰릴 상황으로 테스트하였을 때 데이터베이스는 안정적인 것을 알 수 있었습니다.

DB 자체 최적화는 필요가 없었지만 쿼리 테스트를 해보니 시간표 조회와 강의 조회 시 N+1 문제가 발생하였습니다.

N+1 문제 해결과 쿼리의 성능을 향상시키기 위해 쿼리 최적화를 진행하였습니다.

## 쿼리 최적화
쿼리 최적화 전 비교할 수 있는 측정 기준이 있어야 합니다.

일반적으로 쿼리 성능을 측정하기 위해서는 다음과 같은 기준을 사용할 수 있습니다.

- 실행 시간: 쿼리 실행에 소요되는 시간
- I/O: 쿼리 실행에 필요한 데이터베이스 I/O
- 메모리 사용량: 쿼리 실행에 필요한 메모리 사용량

이 중 실행 시간을 측정하여 성능 비교를 하였습니다.

시간표 조회와 강의 조회(구분으로 조회, 학과명으로 조회, 과목 코드로 조회, 대학으로 조회, 전공명으로 조회)에서 모두 N+1 문제가 발생하는 것을 확인할 수 있었습니다.

N+1 문제는 연관관계가 설정된 엔티티를 조회할 때 조회된 엔티티 개수(N)만큼 연관된 엔티티를 조회하기 위해 추가적인 쿼리가 발생하는 문제를 의미합니다.

N+1 문제를 해결하기 위해서 Fetch Join을 적용하였습니다.

QueryDSL을 사용하면 쿼리의 가독성과 재사용성을 높일 수 있고 JPA보다 더 효율적인 쿼리를 생성할 수 있기 때문에 QueryDSL을 사용하여 Fetch Join을 하였습니다.

### 쿼리 성능 측정 결과
#### 시간표 조회
JPA

Query execution time: 24 ms<br>
Query execution time: 13 ms<br>
Query execution time: 16 ms<br>
Query execution time: 14 ms<br>
Query execution time: 13 ms<br>
Query execution time: 15 ms<br>
Query execution time: 14 ms<br>
Query execution time: 15 ms<br>
Query execution time: 20 ms<br>
Query execution time: 14 ms<br>

QueryDSL

Query execution time: 110 ms<br>
Query execution time: 15 ms<br>
Query execution time: 14 ms<br>
Query execution time: 14 ms<br>
Query execution time: 23 ms<br>
Query execution time: 14 ms<br>
Query execution time: 15 ms<br>
Query execution time: 15 ms<br>
Query execution time: 12 ms<br>
Query execution time: 15 ms<br>

#### 강의 조회
구분으로 조회

JPA

Query execution time: 255 ms<br>
Query execution time: 273 ms<br>
Query execution time: 511 ms<br>
Query execution time: 248 ms<br>
Query execution time: 260 ms<br>
Query execution time: 261 ms<br>
Query execution time: 264 ms<br>
Query execution time: 249 ms<br>
Query execution time: 253 ms<br>
Query execution time: 258 ms<br>

QueryDSL

Query execution time: 173 ms<br>
Query execution time: 40 ms<br>
Query execution time: 41 ms<br>
Query execution time: 33 ms<br>
Query execution time: 42 ms<br>
Query execution time: 36 ms<br>
Query execution time: 34 ms<br>
Query execution time: 34 ms<br>
Query execution time: 32 ms<br>
Query execution time: 36 ms<br>

#### 학과명으로 조회
JPA

Query execution time: 198 ms<br>
Query execution time: 193 ms<br>
Query execution time: 175 ms<br>
Query execution time: 167 ms<br>
Query execution time: 176 ms<br>
Query execution time: 183 ms<br>
Query execution time: 176 ms<br>
Query execution time: 167 ms<br>
Query execution time: 174 ms<br>
Query execution time: 186 ms<br>

QueryDSL

Query execution time: 55 ms<br>
Query execution time: 9 ms<br>
Query execution time: 9 ms<br>
Query execution time: 8 ms<br>
Query execution time: 8 ms<br>
Query execution time: 9 ms<br>
Query execution time: 9 ms<br>
Query execution time: 9 ms<br>
Query execution time: 9 ms<br>
Query execution time: 8 ms<br>

#### 과목 코드로 조회
JPA

Query execution time: 31 ms<br>
Query execution time: 31 ms<br>
Query execution time: 26 ms<br>
Query execution time: 27 ms<br>
Query execution time: 26 ms<br>
Query execution time: 29 ms<br>
Query execution time: 29 ms<br>
Query execution time: 40 ms<br>
Query execution time: 33 ms<br>
Query execution time: 42 ms<br>

QueryDSL

Query execution time: 19 ms<br>
Query execution time: 17 ms<br>
Query execution time: 17 ms<br>
Query execution time: 17 ms<br>
Query execution time: 17 ms<br>
Query execution time: 15 ms<br>
Query execution time: 16 ms<br>
Query execution time: 16 ms<br>
Query execution time: 15 ms<br>
Query execution time: 17 ms<br>

#### 대학으로 조회
JPA

Query execution time: 174 ms<br>
Query execution time: 167 ms<br>
Query execution time: 412 ms<br>
Query execution time: 178 ms<br>
Query execution time: 184 ms<br>
Query execution time: 188 ms<br>
Query execution time: 187 ms<br>
Query execution time: 162 ms<br>
Query execution time: 174 ms<br>
Query execution time: 167 ms<br>

QueryDSL

Query execution time: 25 ms<br>
Query execution time: 18 ms<br>
Query execution time: 19 ms<br>
Query execution time: 20 ms<br>
Query execution time: 22 ms<br>
Query execution time: 19 ms<br>
Query execution time: 25 ms<br>
Query execution time: 17 ms<br>
Query execution time: 15 ms<br>
Query execution time: 17 ms<br>

#### 전공명으로 조회
JPA

Query execution time: 134 ms<br>
Query execution time: 111 ms<br>
Query execution time: 130 ms<br>
Query execution time: 116 ms<br>
Query execution time: 119 ms<br>
Query execution time: 110 ms<br>
Query execution time: 126 ms<br>
Query execution time: 126 ms<br>
Query execution time: 120 ms<br>
Query execution time: 113 ms<br>

QueryDSL

Query execution time: 27 ms<br>
Query execution time: 8 ms<br>
Query execution time: 8 ms<br>
Query execution time: 8 ms<br>
Query execution time: 8 ms<br>
Query execution time: 8 ms<br>
Query execution time: 9 ms<br>
Query execution time: 9 ms<br>
Query execution time: 8 ms<br>
Query execution time: 9 ms<br>

그래프 보면 시간표 조회는 시간이 평균적으로 늘어났지만 예상 트래픽이 많지 않고, 늘어난 시간이 0.5ms로 미비하기 때문에 조회 성능에 영향을 주지 않는다고 판단했습니다. 그러나 N+1 문제를 해결하여 Select문의 개수를 줄여 성능을 향상시켰습니다.

또한 강의 조회를 보면 N+1 문제를 해결하여 Select문의 개수를 줄인 것뿐만 아니라 시간도 최소 30.75ms에서 16.5ms(46.34% 단축), 최대 178.75ms에서 8.75ms(95.10% 단축)로 줄어 성능을 최적화시켰습니다.