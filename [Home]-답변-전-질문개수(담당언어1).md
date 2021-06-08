> # 답변 전 질문개수(담당언어1)
    GET /home/beforeAns1

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |userLang1|String|담당언어1, 2|O|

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
    |beforeAns1|String|담당언어1에 해당하는 답변 전 질문개수|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "답변 전 질문개수 불러오기 성공 (1).",
        "data": {
            'beforeAns1': 'JAVA'
        }
    }
~~~
