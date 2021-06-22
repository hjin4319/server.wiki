> # [모든 질문]에서 질의응답 상태 및 담당언어로 2중 필터링된 질문 리스트 가져오기
    GET /allQuestions/:ansStatus/:langStatus/:lang1/:lang2 (Path)

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |ansStatus|String|질의응답 관련 3개의 탭 중 1개를 선택한 상태: (답변 전: "before", 답변 완료: "done", 자주 묻는 질문: "done"으로 선택된 질문 중 OrganizeFlag값으로 필터링)|O|
    |langStatus|String|담당언어 관련 3개의 탭 중 1개를 선택한 상태: (ALL: "0", 담당언어1: "1", 담당언어2: "2")|O|
    |lang1|String|자신의 담당언어1 (설정값이 없을 때는 "Null"(String)로 넘어와야 함)|O|
    |lang2|String|자신의 담당언어2 (설정값이 없을 때는 "Null"(String)로 넘어와야 함)|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |status|Int||
    |success|Boolean||
    |message|String||
    |data|{questions}|2중 필터링된 질문 리스트|

* Questions

    |name|type|description|
    |:---:|:---:|:---:|
    |Id|Int|질문 게시글 고유 번호|
    |Writer|String|질문 게시글 작성자 (학생)|
    |Languages|String|질문 게시글과 관련된 언어|
    |Title|String|질문 제목|
    |Contents|String|질문 내용|
    |AnsStatus|String|질의응답 상태 (답변 전: "before", 답변 완료: "done")|
    |StarFlag|Int|'답변 완료'에서 '자주 묻는 질문'으로 넘길지 말지를 결정하는 별표 표시 Flag (넘김: 1(true), 넘기지 않음: 0(false))|
    |OrganizeFlag|Int|'자주 묻는 질문'에서 답변 정리 필요, 답변 정리 완료를 표시하는 Flag (정리 완료: 1(true), 정리 필요: 0(false))|

* Sample 1 (답변 전)
~~~

    "status": 200,
    "success": true,
    "message": "답변 전 + ALL + 불러오기 성공.",
    "data": {
        "questions": [
            {
                "Id": 1,
                "Writer": "김수진",
                "Languages": "C++",
                "Title": "C++ 2차원 배열 질문 드립니다.",
                "Contents": "C++ 2차원 배열에서 첫 번째 배열과 두 번째 배열을 각각 랜덤으로 받아 두 배열을 더하는 것인데요. 근데 실행하면 a,b 배열이 모두 같은 배열로 떠요... 어떻게 고쳐야 할까요?",
                "AnsStatus": "before",
                "StarFlag": 0,
                "OrganizeFlag": 0
            },
            {
                "Id": 4,
                "Writer": "홍채연",
                "Languages": "Java",
                "Title": "Java Runtime 에러가 납니다.",
                "Contents": "Java 질문 내용입니다.",
                "AnsStatus": "before",
                "StarFlag": 0,
                "OrganizeFlag": 0
            },
            {
                "Id": 6,
                "Writer": "이다인",
                "Languages": "C",
                "Title": "C언어 변수 선언 질문 드립니다.",
                "Contents": "C 언어 질문 내용 입니다.",
                "AnsStatus": "before",
                "StarFlag": 0,
                "OrganizeFlag": 0
            },
            {
                "Id": 7,
                "Writer": "신현주",
                "Languages": "Swift",
                "Title": "Class와 Struct 차이 궁금합니다.",
                "Contents": "Swift 질문 내용입니다.",
                "AnsStatus": "before",
                "StarFlag": 0,
                "OrganizeFlag": 0
            }
        ]
    }
}
~~~

* Sample 2 (답변 완료)
~~~
{
    "status": 200,
    "success": true,
    "message": "답변 완료 + 선택한 담당언어1 + 불러오기 성공.",
    "data": {
        "questions": [
            {
                "Id": 3,
                "Writer": "최승희",
                "Languages": "자료구조",
                "Title": "C언어로 스택 구현하기 질문 드려요.",
                "Contents": "자료구조 질문 내용입니다.",
                "AnsStatus": "done",
                "StarFlag": 1,
                "OrganizeFlag": 0
            }
        ]
    }
~~~

* Sample 3 (자주 묻는 질문)
~~~
{
    "status": 200,
    "success": true,
    "message": "자주 묻는 질문 + 선택한 담당언어1 + 불러오기 성공.",
    "data": {
        "questions": [
            {
                "Id": 2,
                "Writer": "박은하",
                "Languages": "Kotlin",
                "Title": "Android Studio에서 Kotlin 사용하고 싶어요.",
                "Contents": "Kotlin 질문 내용입니다.",
                "AnsStatus": "done",
                "StarFlag": 1,
                "OrganizeFlag": 1
            }
        ]
    }
}
~~~