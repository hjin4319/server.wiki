> # 자신의 질문 목록 가져오기
    GET /question/myList/:userId (Path)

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
    |data|{myList}||

* myList

    |name|type|description|
    |:---:|:---:|:---:|
    |Id|Int|게시글 고유 번호|
    |Writer|String|작성자|
    |Languages|String|수강 과목|
    |Title|String|제목|
    |Contents|String|내용|

* Sample
~~~
{
    "status": 200,
    "success": true,
    "message": "자신의 질문 목록 가져오기 성공.",
    "data": {
        "myList": [
            {
                "Id": 10,
                "Writer": "고현진",
                "Languages": "데이터베이스 기초",
                "Title": "Key와 Value의 관계에 대해 질문 드립니다.",
                "Contents": "데이터베이스 기초에 관한 질문입니다."
            },
            {
                "Id": 11,
                "Writer": "고현진",
                "Languages": "Java 프로그래밍 기초",
                "Title": "스레드와 예외 처리에 대해 질문 드립니다.",
                "Contents": "Java 프로그래밍 기초에 관한 질문입니다."
            }
        ]
    }
}
~~~


