> # 학생 관련 공지사항 (목록)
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
    |data|{notice}||

* Notice

    |name|type|description|
    |:---:|:---:|:---:|
    |Id|Int|게시글 고유 번호|
    |Title|String|제목|
    |Contents|String|내용|
    |Date|String|작성 날짜|

* Sample
~~~
    {
        "status": 200,
        "success": true,
        "message": "학생 관련 공지사항 불러오기 성공.",
        "data": {
            "notice": [
                {
                    "Id": 1,
                    "Title": "Android Studio 설치 및 기초 설정",
                    "Contents": "프로그램 툴 설치에 관한 내용입니다.",
                    "Date": "2021-03-09"
                },
                {
                    "Id": 2,
                    "Title": "Java 환경 변수 설정",
                    "Contents": "환경 변수 추가 및 수정에 관한 내용입니다.",
                    "Date": "2021-03-15"
                }
            ]
        }
    }
~~~

* 참고 (목록 X, 전체 데이터) 
~~~
"data": {
        "notice": [
            {
                "Id": 1,
                "Title": "Android Studio 설치 및 기초 설정",
                "Lesson": "Java 프로그래밍 기초",
                "Link": "https://youtu.be/tAF40LXS6Go",
                "Contents": "프로그램 툴 설치에 관한 내용입니다.",
                "Date": "2021-03-09"
            },
            {
                "Id": 2,
                "Title": "Java 환경 변수 설정",
                "Lesson": "모바일 프로그래밍",
                "Link": "https://youtu.be/cWyrDPu-tfY",
                "Contents": "환경 변수 추가 및 수정에 관한 내용입니다.",
                "Date": "2021-03-15"
            }
        ]
    }
~~~