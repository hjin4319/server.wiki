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
    |data|{questions}||

* Questions

    |name|type|description|
    |:---:|:---:|:---:|
    |Id|Int|게시글 고유 번호|
    |Title|String|질문 제목|
    |Languages|String|질문과 관련된 언어|
    |Writer|String|질문 작성자(학생)|

* Sample
~~~
{
    "status": 200,
    "success": true,
    "message": "답변 중 ALL 질문 목록 불러오기 성공.",
    "data": {
        "questions": [
            {
                "Id": 1,
                "Title": "C++ 2차원 배열 질문 드립니다.",
                "Languages": "C++",
                "Writer": "김수진"
            },
            {
                "Id": 2,
                "Title": "Android Studio에서 Kotlin 사용하고 싶어요.",
                "Languages": "Kotlin",
                "Writer": "박은하"
            },
            {
                "Id": 3,
                "Title": "C언어로 스택 구현하기 질문 드려요.",
                "Languages": "자료구조",
                "Writer": "최승희"
            },
            {
                "Id": 4,
                "Title": "Java Runtime 에러가 납니다.",
                "Languages": "Java",
                "Writer": "홍채연"
            },
            {
                "Id": 5,
                "Title": "DB Where절 관련 질문이 있습니다.",
                "Languages": "데이터베이스",
                "Writer": "강유진"
            },
            {
                "Id": 6,
                "Title": "C언어 변수 선언 질문 드립니다.",
                "Languages": "C",
                "Writer": "이다인"
            },
            {
                "Id": 7,
                "Title": "Class와 Struct 차이 궁금합니다.",
                "Languages": "Swift",
                "Writer": "신현주"
            },
            {
                "Id": 8,
                "Title": "파이썬 self 매개 변수 관련해서 질문 드립니다.",
                "Languages": "Python",
                "Writer": "노지아"
            }
        ]
    }
}
~~~
