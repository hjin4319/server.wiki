> # 담당언어1, 2
    POST /home/language

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userLang1|String|담당언어1|O|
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
    |lang1|String|담당언어1|
    |lang2|String|담당언어2|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "담당언어 업데이트 성공.",
        "data": {
            "lang1": "JAVA",
            "lang1": "JS",
        }
    }
~~~
