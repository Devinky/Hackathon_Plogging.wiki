## 🙋‍♀️USER-SIGN API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|USER-SIGNUP|**POST** /signup|회원가입 요청|**HTTP Request Body**<br> **form-data**<br> ["memberId" : "String", "memberPassword" : "String", "memberName" : "String", "memberEmail" : "String", "memberAddress" : "String", "memebrIntro" : "String"]|성공(200) : 가입완료 메시지|
|USER-SIGNIN|**POST** /signin|로그인 요청|**HTTP Request Body**<br> ["memberId : "String", "memberPassword" : "String"]| 성공(200) : token 발행<br> 실패 : ID, PW 재확인 메시지|


## 🙍‍♀️USER-PERSONAL API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|USER-MYPAGE|**GET** /member/mypage/{memberKey}|회원정보 조회|**URI**<br> (BigInt)memberKey<br> **HTTP Request Header**<br> token|성공(200) : **JSON** memberDto<br> 실패(RuntimeError) : 회원 확인 불가 or 로그인 정보 불일치|
|USER-UPDATE|**PATCH** /member/update/{memberKey}|회원정보 수정|**URI**<br> (BigInt)memberKey<br> **HTTP Request Header**<br> token<br> **form-data**<br> ["memberPassword" : "String", "memberEmail" : "String", "memberAddress" : "String", "memberName" : "String", "memberIntro" : "String"]|성공(200) : 수정완료 메시지|
|USER-DELETE|**DELETE** /member/delete/{memberKey}|회원 탈퇴|**URI**<br> (BigInt)memberKey<br> **HTTP Request Header**<br> token|성공(200) : 탈퇴 완료 메시지| 
