### 휴가 신청 서버
#### 주소
```
```

* 유저페이지
   * [로그인](https://github.com/syndersonLEE/make-request-vacation/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)   /user/signin POST
   * [회원가입]()   /user/signup POST (테스트용)
------
* 게시판
   * [휴가신청리스트]()   /list GET
   * [휴가상태보기]()   /list/{vacationIdx} GET
------
* 휴가신청
   * [휴가신청하기]()   /vacation POST
   * [휴가신청하기/조회]() /vacation/{vacationIdx}  GET
   * [휴가취소하기]()   /vacation/{vacationIdx}/cancel DELETE
------
* 마이페이지
   * [마이페이지]()   /mypage GET