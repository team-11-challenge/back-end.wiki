# Level1: Local test

백앤드 서버 구매 결정 이전에, 주요 기능들을 로컬에서 테스트하여 서버의 스펙 정도와 로드밸런싱 필요 유무, 개선 사항 파악.

## 수강 신청
  - 기능의 사용 특성: 수강신청 시간인 14:00 정각이 될 때, 모든 학생이 동시에 수강신청을 클릭하게 됨. 따라서 Active User가 최대 20,000명이 발생할 것으로 예상
  - 로컬 환경: M1칩(8코어, 16GB)
  - 스파이크 테스트
    - 스레드 수: 4000
    - 반복: 5
      → OS 상에서 최대 스레드 생성 수가 정해져 있으므로 스레드수를 줄이고 반복시켜줌
      → 로드밸런싱이 필요한 이유
            
  - 결과

    <img width="1000" src="https://github.com/team-11-challenge/back-end/assets/130289388/c12ca789-f019-427b-ae33-d940cd180da2">
    
    
    <img width="1000" src="https://github.com/team-11-challenge/back-end/assets/130289388/4c3bb0db-3c15-474d-a2dd-7399d497e6e0">

    - TPS: 966.44 → 목표 TPS 이내
    - 오류: 1.24% → 데드락, 소켓 에러 등
    - 평균 응답시간: 2872.1 ms → 3초이내 지만 기타 시나리오를 고려해 개선 필요
    - 동시성 이슈 발생 → 다음주부터 동시성 제어 처리 예정

## 로그인
  - 기능의 사용 특성: 수강 신청 전, 미리 로그인 할 수 있기 때문에 20000명의 학생 중 최대 500명의 Active User 예상
  - 로컬 환경: 13th Gen Intel(R) Core(TM) i5-1335U / 16GB
  - 사용 특성을 고려한 테스트 방식
    - 표본: 20000명의 학생 데이터 생성
    - 각 단계 별 100명 증가, 총 5단계로 나누어 부하 테스트 진행
    - 1초에 10 threads 증가
    - 1~4단계 도달 시: 30초 부하 유지, 5단계: 3분 부하 유지
    - 최종 단계(5단계) 도달 후에는 점진적으로 부하 제거(1초에 5 threads 종료)
    - 테스트 그래프
        
      <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/98abe6d8-f745-4e59-af28-f8d6848e94e5"> 
  
  - 테스트 결과
    - 전체 통계
      - 오류 발생 없이 모든 표본(36064개)이 테스트를 통과함.
      - 전체 통계표

        <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/f4e0308e-508f-45a6-adca-9aebf86758e0"> 
               

    - 시간별 응답시간 통계
      - 약 350명 이상의 Active User 부터 응답 시간이 4초를 초과하는 것을 알 수 있음.
      - 오류가 발생하지 않았던 것과 크게 기울기가 증가한 부분이 없는 것으로 Api가 안정된 처리를 진행함을 알 수 있음.
      - 시간별 응답시간 그래프
                
        <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/ca3e372b-2585-4502-85ba-6dd7cb4f9243"> 
                
    - TPS(Transactions Per Second) 통계
      - 부하에 단계별 증가에도 일정한 처리율을 보임.
        - 500명 접속자의 3분 트래픽 유지 상황에서도 변하지 않았음.
      - TPS 그래프
        
        <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/a7178cb4-8f3e-4498-a1c4-78dbf6aeeb5c">    
                
    - 개선 필요 사항
      - 처리 효율 면에서 안정된 상황으로 판단(추후 구매 서버 상황에 따라 목표 설정 가능)
      - 트래픽 증가(350명 이상) 시 응답 시간 개선 (목표: 3초 이내)

## 장바구니 신청  
  - 기능의 사용 특성: 수강 신청과 다르게 장바구니 신청은 예비 기간에 분산 신청이 가능하다. 즉, 같은 시간에 큰 트래픽이 발생하지는 않음.
    - 또한, 학생마다 수강 필수 과목이 상이하기 때문에 트래픽이 유지될 확률도 적음.
    - 따라서 최대 Active User 80명(일반적인 수강 가능 인원의 2배)의 부하 테스트와 1000명의 스파이크 테스트를 시행
  - 로컬 환경: 13th Gen Intel(R) Core(TM) i5-1335U / 16GB
  - 사용 특성을 고려한 테스트 방식
    - 표본: 20000명의 학생 데이터 생성
    - 부하테스트
      - 각 단계 별 20명 증가, 총 4단계로 나누어 부하 테스트 진행
      - 1초에 20 threads 증가
      - 1~3단계 도달 시: 10초 부하 유지, 4단계: 10초 부하 유지
      - 최종 단계(4단계) 도달 후에는 점진적으로 부하 제거(1초에 2 threads 종료)
      - 테스트 그래프
        
        <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/a71da995-c6bc-4c4a-9f26-f1cef2a004b4">   

    - 스파이크 테스트
      - 1000 threads, 1초 실행
  - 테스트 결과
    - 부하테스트 결과
      - 전체 통계
        - 64612 개의 표본 중 196개의 오류 발생(0.3%)
        - 응답에 실패한 Thread가 계속 재요청을 보냈기 때문에 window 설정 thread를 초과하여 오류 발생.
        - 전체 통계표

          <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/ea962541-ba1f-46ca-9617-eb349b0f683c"> 
                            
      - 시간별 응답시간 통계
        - 모든 응답시간이 1초 이내로 형성되었음.
        - 시간별 응답시간 그래프
                    
           <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/c5ca79b5-7f22-4b50-842b-ed382ae93764"> 
                    
      - TPS(Transactions Per Second) 통계
        - TPS 수치가 일정하게 유지되지 않고, 처리되지 않은 Thread들이 발생하였음.
        - 테스트 종료 시점에는 계속 생성된 실패 Thread들로 인하여 오류가 발생
        - TPS 그래프
          
          <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/5d41db0c-c129-49eb-88e1-2479830028f3">            
                 
                    
    - 스파이크 테스트 결과
      - 오류 발생 없이 모든 표본(1000개)이 테스트를 통과함.
      - 전체 통계표
        
        <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/002c8336-b460-421a-a788-514bf5d085ac">
          
      - 응답 시간이 전체적으로 증가하였음. 하지만 수용 가능한 수준으로 판단(3초 이내)
      - 응답시간 그래프
        
         <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/a71a9db4-7918-47f3-b3d9-5d9a45ce6f43">
   
   - 종합 개선 필요 사항
     - 응답 시간이 양호하지만, 요청 실패를 줄이거나 요청을 분산하여 생성 Thread 개수를 관리할 필요가 있음
     - 먼저 쿼리 성능 또는 장바구니 신청 기능(동시성 제어)의 개선이 필요함.
     - 이후 서버 성능에 따라 로드 밸런싱을 도입.                
          
## 시간표 조회
  - 기능의 사용 특성: 시간표 조회는 수강신청만큼 큰 트래픽이 발생하지 않는다고 판단
  - 로컬 환경: M1칩(8코어, 8GB)
  - 사용 특성을 고려한 테스트 방식
    - 표본: 20000명의 학생 데이터 생성
    - 부하테스트
      - 각 단계 별 50명 증가, 총 4단계로 나누어 부하 테스트 진행
      - 1초에 10 threads 증가
      - 1~3단계 도달 시: 10초 부하 유지, 4단계: 10초 부하 유지
      - 최종 단계(4단계) 도달 후에는 점진적으로 부하 제거(1초에 2 threads 종료)
      - 테스트 그래프
        
        <img width="900" src="https://github.com/team-11-challenge/back-end/assets/95194606/2cb9f8c0-70eb-4fcc-af0c-ecade99193eb">   

            
  - 결과
    - 전체 통계
      - 57350개의 표본 모두 성공
      - 전체 통계표

      <img width="900" src="https://github.com/team-11-challenge/back-end/assets/95194606/f5c84acb-5af6-4202-befa-25b3bc231d77">
    
    - 시간별 응답시간 통계
      - 최대 응답시간이 27.5ms 미만으로 1초 이내로 형성되었음
      - 시간별 응답시간 그래프

      <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/a9118616-8c4e-4875-9dfc-965cf014bd37">

    - TPS(Transactions Per Second) 통계
      - TPS가 감소하는 경향을 보임

      <img width="900" src="https://github.com/team-11-challenge/back-end/assets/130289388/5506c13c-26a9-4ce5-b718-3a8874f975a9">

 - 종합 평가
    - 큰 트래픽이 몰리지 않을 것이라고 예상하고 응답시간과 TPS가 안정적이므로 개선 필요성이 보이지 않음