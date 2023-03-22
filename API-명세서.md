## 회원

가입
```
POST /users
```

```
Request
{
"id" : "abc",
"password" : " ",
"student_num" : 12345678,
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
}
```
Response

```
SUCCESS { "code" : 200, "message" : "Success" }
```
```
FAIL { "code" : 500, "message" : "Fail" }
```