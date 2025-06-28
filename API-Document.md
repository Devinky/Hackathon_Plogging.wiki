## 🙋‍♀️USER-SIGN API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|USER-SIGNUP|**POST** /signup|회원가입 요청|**Body**<br> form-data<br> ```{"memberId" : "String", "memberPassword" : "String", "memberName" : "String", "memberEmail" : "String", "memberAddress" : "String", "memebrIntro" : "String"}```|**Status 200 : ok**<br> ```(String)가입완료```|
|USER-SIGNIN|**POST** /signin|로그인 요청|**Body**<br> ```{"memberId : "String", "memberPassword" : "String"}```| **Status 200 : ok**<br> ```token```<br> **실패**<br> ```(String)ID, PW 재확인```|
<br>

## 🙍‍♀️USER-PERSONAL API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|USER-MYPAGE|**GET** /member/mypage/{memberKey}|회원정보 조회|**URI Param**<br> ```(BigInt)memberKey```<br> **Header**<br> ```Authorization : token```|**Status 200 : ok**<br> **Body**<br> JSON<br> ```memberDto```<br> **실패(RuntimeError)**<br> ```회원 확인 불가 or 로그인 정보 불일치```|
|USER-UPDATE|**PATCH** /member/update/{memberKey}|회원정보 수정|**URI Param**<br> ```(BigInt)memberKey```<br> **Header**<br> ```Authorization : token```<br> **Body**<br> form-data<br> ```{"memberPassword" : "String", "memberEmail" : "String", "memberAddress" : "String", "memberName" : "String", "memberIntro" : "String"}```|**Status 200 : ok**<br> ```(String)수정 완료```|
|USER-DELETE|**DELETE** /member/delete/{memberKey}|회원 탈퇴|**URI Param**<br> ```(BigInt)memberKey```<br> **Header**<br> ```Authorization : token```|**Status 200 : ok**<br> ```(String)탈퇴 완료```|
<br>

## 🏃‍♂️PLOGGING-RECORD API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|PL-START|**GET**<br> /plogging/do/start/{memberKey}|플로깅 기록 시작|**URI Param**<br> ```(BigInt)memberKey```<br> **Header**<br> ```Authorization : token```<br> **Body**<br> JSON<br> ```(BigInt)latitude, (BigInt)longitude```|**Status 200 : ok**<br> **Body**<br> ```(BigInt)ploggingRecordKey```|
|PL-UPDATE|**GET**<br> /plogging/do/location/{recordKey}|플로깅 중 위치 좌표 업데이트|**URI Param**<br> ```(BigInt)recordKey```<br> **Header**<br> ```Authorization : token```<br> **Body**<br> JSON<br> ```{(BigInt)latitude, (BigInt)longitude}```|**Status 200 : ok**<br> **Body**<br> ```(String)Location Check Ok```
|PL-END|**GET**<br> /plogging/do/end/{recordKey}|플로깅 기록 종료|**URI Param**<br> `(BigInt)recordKey`<br> **Header**<br> ```Authorization : token```<br> **Body**<br> form-data<br> • `file : Multipart-File`<br> • `record.trashCategory : (ArrayList)`<br> • `record.ploggingMemo: "String"`<br> • `record.ploggingTime: (int)`<br> • `record.recordAttachImage : (int)`<br> • `location.latitude : (BigInt)`<br> • `location.longitude : (BigInt)`|**Status 200 : ok**<br> **Body**<br> ```(String)Plogging Done```|
<br>

## 🚶‍♂️PLOGGING-RECORD-VIEW API
|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|PL-V-PRESENT|**GET**<br> /plogging/view/{memberKey}|플로깅 기록 조회(현재 달)|**URI**<br> : (BigInt)memberKey<br> **HTTP Request Header**<br> : Authorization - token| 