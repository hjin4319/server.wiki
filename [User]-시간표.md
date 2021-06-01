> # 시간표
    GET /user/timetable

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
            "imageUrl": "https://adviser-timetable.s3.ap-northeast-2.amazonaws.com/timetable.PNG"
        }
    }
~~~
