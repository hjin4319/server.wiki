> # 담당언어1, 2
    POST /home/language

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |userLang1|String|담당언어1|O|
    |userLang1|String|담당언어1|O|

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
    |imageUrl|String|S3에 등록된 시간표 이미지 url|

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
