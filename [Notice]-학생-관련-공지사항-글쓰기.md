> # 학생 관련 공지사항 글쓰기
    POST /notice/student/write

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |title|String|제목|O|
    |lesson|String|수업|O|
    |link|String|(유튜브)링크|O|
    |contents|String|내용|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |status|Int||
    |success|Boolean||
    |message|String||
    |data|Data||

* Data

    |name|type|description|
    |:---:|:---:|:---:|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "학생 공지사항 작성하기 성공.",
        "data": {
            "token": null
        }
    }
~~~
