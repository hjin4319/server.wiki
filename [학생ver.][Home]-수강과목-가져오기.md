> # 수강과목 가져오기
    GET /home/subject/:userId (Path)

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |status|Int||
    |success|Boolean||
    |message|String||
    |data|Data||

* Data (가변적)

    |name|type|description|
    |:---:|:---:|:---:|
    |userSub1|String|수강과목1|
    |userSub2|String|수강과목2|
    |userSub3|String|수강과목3|
    |userSub4|String|수강과목4|
    |userSub5|String|수강과목5|
    |userSub6|String|수강과목6|
    |userSub7|String|수강과목7|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "수강과목이 2개 선택되어 있습니다.",
        "data": {
            "userSub1": "Java",
            "userSub1": "자료구조"
        }
    }
~~~
