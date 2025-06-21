## 🙋‍♀️USER-SIGN API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|USER-SIGNUP|**POST** /signup|회원가입 요청|**HTTP Request Body**<br> **form-data**<br> : ["memberId" : "String", "memberPassword" : "String", "memberName" : "String", "memberEmail" : "String", "memberAddress" : "String", "memebrIntro" : "String"]|**성공(200)**<br> 가입완료 메시지|
|USER-SIGNIN|**POST** /signin|로그인 요청|**HTTP Request Body**<br> : ["memberId : "String", "memberPassword" : "String"]| **성공(200)**<br> token 발행<br> **실패**<br> ID, PW 재확인 메시지|
<br>

## 🙍‍♀️USER-PERSONAL API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|USER-MYPAGE|**GET** /member/mypage/{memberKey}|회원정보 조회|**URI**<br> : (BigInt)memberKey<br> **HTTP Request Header**<br> : Authorization - token|**성공(200)**<br> **JSON** - memberDto<br> **실패(RuntimeError)**<br> 회원 확인 불가 or 로그인 정보 불일치|
|USER-UPDATE|**PATCH** /member/update/{memberKey}|회원정보 수정|**URI**<br> : (BigInt)memberKey<br> **HTTP Request Header**<br> : Authorization - token<br> **HTTP Request Body**<br> **form-data**<br> : ["memberPassword" : "String", "memberEmail" : "String", "memberAddress" : "String", "memberName" : "String", "memberIntro" : "String"]|**성공(200)**<br> 수정완료 메시지|
|USER-DELETE|**DELETE** /member/delete/{memberKey}|회원 탈퇴|**URI**<br> : (BigInt)memberKey<br> **HTTP Request Header**<br> : Authorization - token|**성공(200)**<br> 탈퇴 완료 메시지|
<br>

## 🏃‍♂️PLOGGING-RECORD API

|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|PL-START|**GET**<br> /plogging/do/start/{memberKey}|플로깅 시작|**URI**<br> : (BigInt)memberKey<br> **HTTP Request Header**<br> : Authorization - token<br> **HTTP Request Body**<br> : **JSON** - (BigInt)latitude, (BigInt)longitude|**성공(200)**<br> Body - ploggingRecordKey Data|
|PL-UPDATE|**GET**<br> /plogging/do/location/{recordKey}|위치 정보 업데이트|**URI**<br> : (BigInt)recordKey<br> **HTTP Request Header**<br> : token<br> **HTTP Request Body**<br> : **JSON** - (BigInt)latitude, (BigInt)longitude|**성공(200)**<br> Body - Location Check Ok 메시지
|PL-END|**GET**<br> /plogging/do/end/{recordKey}|플로깅 종료|**URI**<br> : (BigInt)recordKey<br> **HTTP Request Header**<br> : Authorization - token<br> **HTTP Request Body**<br> **form-data**<br> : 1. file : MultiPart-file<br> 2. record : ["trashCategory" : (ArrayList), "ploggingMemo" : "String", "ploggingTime" : "String", "recordAttachImage" : (int)<br> 3. location : ["latitude" : (BigInt), "longitude" : (BigInt)]|**성공(200)**<br> Body - Plogging Done 메시지|
<br>

## 🚶‍♂️PLOGGING-RECORD-VIEW API
|Interface|End Point|Description|Request Payload|Response Data|
|---------|--------|-----------|----------------|-------------|
|PL-V-PRESENT|**GET**<br> /plogging/view/{memberKey}|플로깅 기록 조회(현재 달)|**URI**<br> : (BigInt)memberKey<br> **HTTP Request Header**<br> : Authorization - token| 