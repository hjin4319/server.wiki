> # 상단 탭에서 따라 필터링 (ALL, 선택과목1, 선택과목2)
    GET /faq/list/:lesson (Path)

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |lesson|String|선택된 과목(ALl or 선택과목1 or 선택과목2 or Null)|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |status|Int||
    |success|Boolean||
    |message|String||
    |data|{faqList}||

* faqList

    |name|type|description|
    |:---:|:---:|:---:|
    |Id|Int|게시글 고유 번호|
    |Title|String|질문 제목|
    |Lesson|String|선택 과목|
    |Date|String|날짜|

* Sample 1 (All 선택 or 기본값 Null로 되어 있을 때)
~~~
{
    "status": 200,
    "success": true,
    "message": "ALL 질문 목록 불러오기 성공.",
    "data": {
        "faqList": [
            {
                "Id": 3,
                "Title": "Python 설치 오류",
                "Lesson": "빅데이터",
                "Date": "2021-04-15"
            },
            {
                "Id": 2,
                "Title": "Java 환경 변수 설정",
                "Lesson": "모바일 프로그래밍",
                "Date": "2021-03-05"
            },
            {
                "Id": 1,
                "Title": "Android Studio 설치 및 기초 설정",
                "Lesson": "Java 프로그래밍 기초",
                "Date": "2021-03-01"
            }
        ]
    }
}
~~~

* Sameple 2 (수강과목이 선택되어 있을 때)
~~~
{
    "status": 200,
    "success": true,
    "message": "선택 과목에 해당하는 질문 목록 불러오기 성공.",
    "data": {
        "questions": [
            {
                "Id": 1,
                "Title": "Android Studio 설치 및 기초 설정",
                "Lesson": "Java 프로그래밍 기초",
                "Date": "2021-03-01"
            }
        ]
    }
}
~~~
