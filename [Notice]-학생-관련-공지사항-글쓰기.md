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
    |data|||

* Data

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

* 작성 예시 
~~~
{
    "userId" : "2017111386",
    "title" : "Kotlin과 Java 비교",
    "lesson" : "모바일 프로그래밍",
    "link" : "https://youtu.be/GcIkrq-mwtg",
    "contents" : "Kotlin 문법과 Java 문법 비교 내용입니다."
}
~~~
