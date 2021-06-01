> # 로그인
    POST /user/login

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |userPwd|String|비밀번호(DEFAULT: userPhone)|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |code|Int||
    |success|Boolean||
    |message|String||
    |data|||
