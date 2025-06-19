## 🙋‍♀️USER-SIGN API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|---------------|-------------|
|USER-SIGNUP|/signup|회원가입 요청|HTTP Request Body<br> ["memberId" : "String", "memberPassword" : "String", "memberName" : "String", "memberEmail" : "String", "memberAddress" : "String", "memebrIntro" : "String"]|성공 : 가입완료 메시지|
|USER-SIGNIN|/signin|로그인 요청|HTTP Request Body<br> ["memberId : "String", "memberPassword" : "String"]| 성공 : token 발행<br> 실패 : ID, PW 재확인 메시지|
