> # 회원가입
    POST /user/join

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String||학번|
    |userName|String||이름|
    |userPhone|String||전화번호(-제외)|


* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |code|Int||
    |message|String||
    |data|User|생성된 유저 정보|

* User
* Sample