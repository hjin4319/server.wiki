> # 답변 전 질문개수(담당언어2)
    GET /home/beforeAns2

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userId|String|학번|O|
    |userLang2|String|담당언어2|O|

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
        "message": "답변 전 질문개수 불러오기 성공 (2).",
        "data": {
            'beforeAns2': 'JS'
        }
    }
~~~
