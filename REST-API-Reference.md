# API
## auth

Members | Descriptions
-- | --
POST `/api/auth/login` | [로그인](https://github.com/team-11-challenge/back-end/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)

## courses

Members | Descriptions
-- | --
GET `/api/courses?collegeId=1&sortNm=1&year=2023&semester=2` | [강의조회](https://github.com/team-11-challenge/back-end/wiki/%EA%B0%95%EC%9D%98%EC%A1%B0%ED%9A%8C)

## basket

Members | Descriptions
-- | --
POST `/api/basket/{courseId}` | [장바구니 신청(예비 수강 신청)](https://github.com/team-11-challenge/back-end/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EC%8B%A0%EC%B2%AD(%EC%98%88%EB%B9%84-%EC%88%98%EA%B0%95-%EC%8B%A0%EC%B2%AD))
DELETE `/api/basket/{courseId}` | [장바구니 취소(예비 수강신청 취소)](https://github.com/team-11-challenge/back-end/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EC%B7%A8%EC%86%8C(%EC%98%88%EB%B9%84-%EC%88%98%EA%B0%95%EC%8B%A0%EC%B2%AD-%EC%B7%A8%EC%86%8C))
GET `/api/basket` | [장바구니 목록 조회](https://github.com/team-11-challenge/back-end/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)

## registration

Members | Descriptions
-- | --
POST `/api/registration/{courseId}` | [수강신청](https://github.com/team-11-challenge/back-end/wiki/%EC%88%98%EA%B0%95-%EC%8B%A0%EC%B2%AD)
DELETE `/api/registration/{registrationId}` | [수강신청 취소](https://github.com/team-11-challenge/back-end/wiki/%EC%88%98%EA%B0%95%EC%8B%A0%EC%B2%AD-%EC%B7%A8%EC%86%8C)
GET `/api/registration` | [수강신청 목록 조회](https://github.com/team-11-challenge/back-end/wiki/%EC%88%98%EA%B0%95%EC%8B%A0%EC%B2%AD-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)

## students

Members | Descriptions
-- | --
GET `/api/students/timetable` | [시간표 조회](https://github.com/team-11-challenge/back-end/wiki/%EC%8B%9C%EA%B0%84%ED%91%9C-%EC%A1%B0%ED%9A%8C)
GET `/api/students/info` | [학생정보 조회](https://github.com/team-11-challenge/back-end/wiki/%ED%95%99%EC%83%9D%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)

## period

Members | Descriptions
-- | --
GET `/api/period` | [기간 조회](https://github.com/team-11-challenge/back-end/wiki/%EA%B8%B0%EA%B0%84-%EC%A1%B0%ED%9A%8C)