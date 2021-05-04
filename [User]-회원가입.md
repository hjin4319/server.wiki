> # 회원가입
    POST /user/join

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userEmail|String||O|
    |userPwd|String||O|
    |userName|String||O|


* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |code|Int||
    |message|String||
    |data|User|생성된 유저 정보|

* User
* Sample