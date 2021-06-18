> # 담당언어1, 2 가져오기
    GET /home/language/:userId (Path)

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

* Data

    |name|type|description|
    |:---:|:---:|:---:|
    |userLang1|String|담당언어1|
    |userLang2|String|담당언어2|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "담당언어1, 2 가져오기 성공.",
        "data": {
                  'userLang1': 'Python',
                  'userLang2': 'C++
        }
    }
~~~
