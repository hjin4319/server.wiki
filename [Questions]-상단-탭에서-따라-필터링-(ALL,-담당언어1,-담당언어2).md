> # 상단 탭에서 따라 필터링 (ALL, 담당언어1, 담당언어2)
    GET /questions/:lang (Path)

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |lang|String|선택된 언어(ALl or 담당언어1 or 담당언어2 or Null)|O|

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
