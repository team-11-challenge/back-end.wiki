# Level4: Lock의 종류에 따른 현 프로젝트의 성능 비교(Local)

비관적 락을 적용하여 동시성 문제를 해결했지만, DB LOCK 이외의 LOCK 을 적용했을 때 성능을 비교하여 최종적인 LOCK을 선정하고자 했다.<br>
따라서, 동시성 문제가 가장 많이 발생할 것으로 예상되는 **수강 신청 API**의 성능을 각각 테스트하였다.<br>
테스트는 로컬 환경(13th Gen Intel(R) Core(TM) i5-1335U / 16GB)에서 진행되었다.

## 비관적락(DB의 Exclusive Lock)
- 테스트 조건: 20000명의 학생 데이터로 4000 threads를 1초에 실행하고, 5번 반복.
- 전체 통계 표
  ![image](https://github.com/team-11-challenge/back-end/assets/130289388/d7728468-ed00-4c98-b984-626c3d41fae7)
- 20000개 표본 모두 오류 없이 통과
- 동시성 제어 성공
- 응답 시간 평균: 6.34초, TPS: 544.62 

## Spin Lock
- 테스트 조건: 20000명의 학생 데이터로 4000 threads를 1초에 실행하고, 5번 반복.
- 전체 통계 표
  ![image](https://github.com/team-11-challenge/back-end/assets/130289388/ff3138ef-fb4b-4295-a716-fc4574a0e909)
- 20000개 표본 모두 오류 없이 통과
- 동시성 제어 성공
- 응답 시간 평균: 20.58초, TPS: 162.03

## Redisson Lock
- 테스트 조건: 20000명의 학생 데이터로 4000 threads를 1초에 실행하고, 5번 반복.
- 전체 통계 표
  ![image](https://github.com/team-11-challenge/back-end/assets/130289388/ba0368b1-cdee-4a63-8230-706fd5fbf2c6)
- 20000개 표본 모두 오류 없이 통과
- 동시성 제어 성공
- 응답 시간 평균: 11.85초, TPS: 297.66 

## 결론: 비관적락 적용
- Spin Lock은 현 프로젝트의 예상 동시 접속(4000명)을 고려했을 때, 응답시간, TPS 수치가 낮았다. 또한, 계속해서 LOCK을 획득하려고 시도하기 때문에 CPU 사용이 높아서 고스펙의 서버가 아니라면 수용하기 어렵다고 판단함.
- Redisson Lock은 락의 Lease Time과 Time Out을 설정할 수 있는 장점이 있지만, 현재의 예상 트래픽 수준에서 오히려 비관적락 보다 낮은 성능 수치를 보임.  
- 결과적으로 비관적락(DB의 exclusive lock)이 Mysql의 격리 레벨을 유지한 상태에서 적용 시 안전성, 성능 측면에서 가장 적합하다고 판단함. 