> # 학생 관련 공지사항
    GET /notice/student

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
    |id|Int 배열|학생 공지사항 게시글 고유 번호|
    |title|String 배열|학생 공지사항 게시글 제목|
    |contents|String 배열|학생 공지사항 게시글 내용|
    |date|String 배열|학생 공지사항 게시글 작성 날짜|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "학생 관련 공지사항 불러오기 성공.",
        "data": {
            {
                    "Id": 1,
                    "Title": "구루2 통합 질문 ",
                    "Contents": "구루2 많이 묻는 질문입니다.",
                    "Date": "2019-03-19"
                },
                {
                    "Id": 2,
                    "Title": "파이썬 문법 기초",
                    "Contents": "파이썬의 간단한 문법 안내입니다. ",
                    "Date": "2019-05-30"
                }
        }
    }
~~~
