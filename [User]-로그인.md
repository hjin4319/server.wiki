> # 로그인
    POST /user/login

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |userPwd|String|비밀번호(DEFAULT: 회원가입 시 userPhone)|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |code|Int||
    |message|String||
