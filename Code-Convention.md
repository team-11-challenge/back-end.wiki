### 네이밍규칙 등: [ Naver Code Convention 적용](https://bestinu.tistory.com/64)

### 세부사항
- 생성자, 빌더패턴 적절하게 사용
- Setter 사용을 최대한 지양하고, 사용 시 공유하기
- dto → 생성자( )   / 추후 리팩토링
- dto(service 계층에서 처리) / controller 에서 의존성 X
- lombok → 생성자주입(@RequiredArgConstructor)
- 추후 원시값, 중복처리 논의(Refactor)
- 기능 구현 완료 시 표시