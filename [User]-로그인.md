> # 로그인
    POST /user/login

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userEmail|String||O|
    |userPwd|String||O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |code|Int||
    |message|String||
