## 🙋‍♀️USER-SIGN API

|Interface|EndPoint|Description|Request Payload|Response Data|
|---------|--------|-----------|---------------|-------------|
|USER-SIGNUP|/signup|회원가입 요청|["memberId" : "String", "memberPassword" : "String", "memberName" : "String", "memberEmail" : "String", "memberAddress" : "String", "memebrIntro" : "String"]|성공 : 가입완료 메시지|
|USER-SIGNIN|/signin|로그인 요청|["memberId : "String", "memberPassword" : "String"| 성공 : token발행<br> 실패 : ID, PW 재확인 메시지|