> # 어드바이저 공지사항 (목록)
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
    |data|{notice}||

* Notice

    |name|type|description|
    |:---:|:---:|:---:|
    |Id|Int|게시글 고유 번호|
    |Title|String|제목|
    |Contents|String|내용|
    |Date|String|날짜|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "어드바이저 공지사항 불러오기 성공.",
        "data": {
            "notice": [
                {
                    "Id": 1,
                    "Title": "어드바이저 근무 일지 작성 안내",
                    "Contents": "근무 일지 작성 방법에 대한 내용입니다.",
                    "Date": "2021-03-05"
                },
                {
                    "Id": 2,
                    "Title": "어드바이저 필독 공지 모음",
                    "Contents": "아래 사항을 반드시 숙지해 주세요.",
                    "Date": "2021-03-21"
                }
            ]
        }
    }
~~~
