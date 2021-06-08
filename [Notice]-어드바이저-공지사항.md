> # 어드바이저 공지사항
    GET /notice/adviser

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    ||||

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
        "message": "이미지 로드 성공",
        "data": {
            'id': 2,
            'title': "어드바이저 근무 일지 작성 안내",
            'contents': SWAD 관련 내용입니다.
        }
    }
~~~
