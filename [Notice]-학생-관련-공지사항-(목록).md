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
    "message": "학생 공지사항 불러오기 성공.",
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
            },
            {
                "Id": 3,
                "Title": "Python 설치 오류",
                "Lesson": "빅데이터",
                "Link": "https://youtu.be/Lnr6VOyMeWg",
                "Contents": "CMD를 통한 설치 오류 해결 방법입니다.",
                "Date": "2021-04-27"
            },
            {
                "Id": 4,
                "Title": "GURU2 많이 묻는 질문",
                "Lesson": "GURU2",
                "Link": null,
                "Contents": "GURU2 해커톤 관련 질문입니다.",
                "Date": "2021-05-03"
            },
            {
                "Id": 5,
                "Title": "스택과 큐 코드 구현",
                "Lesson": "자료구조",
                "Link": "https://youtu.be/WB_BoAgWLNU",
                "Contents": "C언어로 구현한 코드입니다.",
                "Date": "2021-05-12"
            },
            {
                "Id": 6,
                "Title": "MySQL 기초 문법",
                "Lesson": "데이터베이스 기초",
                "Link": "https://youtu.be/vgIc4ctNFbc",
                "Contents": "구문 작성 중 실수하기 쉬운 부분입니다.",
                "Date": "2021-06-01"
            },
            {
                "Id": 7,
                "Title": "데이터베이스 데이터 타입",
                "Lesson": "데이터베이스",
                "Link": "https://youtu.be/4JW-gF1b8DI",
                "Contents": "VARCHAR 타입에 대한 간단한 설명입니다.",
                "Date": "2021-06-07"
            }
        ]
    }
}
~~~