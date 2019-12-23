### 휴가 신청 서버
#### 주소
```
```

* 유저페이지
   * [로그인](https://github.com/syndersonLEE/make-request-vacation/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)   /user/signin POST
   * [회원가입](https://github.com/syndersonLEE/make-request-vacation/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)   /user/signup POST (테스트용)
------
* 게시판
   * [휴가신청리스트](https://github.com/syndersonLEE/make-request-vacation/wiki/%ED%9C%B4%EA%B0%80%EC%8B%A0%EC%B2%AD%EB%A6%AC%EC%8A%A4%ED%8A%B8)   /list GET
   * [휴가상태보기](https://github.com/syndersonLEE/make-request-vacation/wiki/%ED%9C%B4%EA%B0%80%EC%83%81%ED%83%9C%EB%B3%B4%EA%B8%B0)   /list/{vacationIdx} GET
   * [휴가취소하기]()   /vacation/{vacationIdx}/cancel DELETE
------
* 휴가신청
   * [휴가신청하기](https://github.com/syndersonLEE/make-request-vacation/wiki/%ED%9C%B4%EA%B0%80%EC%8B%A0%EC%B2%AD%ED%95%98%EA%B8%B0)   /vacation POST
   * [휴가신청하기/조회](https://github.com/syndersonLEE/make-request-vacation/wiki/%ED%9C%B4%EA%B0%80%EC%8B%A0%EC%B2%AD%ED%95%98%EA%B8%B0-%EC%A1%B0%ED%9A%8C) /vacation  GET