> # 로그인
    POST /user/login

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |userPwd|String|비밀번호(디폴트값: 회원가입 시 입력한 전화번호)|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |code|Int||
    |message|String||
