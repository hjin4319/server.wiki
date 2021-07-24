> # 회원가입
    POST /user/join

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |userName|String|이름|O|
    |userPhone|String|전화번호(-제외)(ex.01012345678)|O|


* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |status|Int||
    |success|Boolean||
    |message|String||
    |data|||

* User
* Sample