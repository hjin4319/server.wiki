> # [모든 질문]에서 질의응답 상태 및 담당언어로 2중 필터링된 질문 리스트 가져오기
    GET /allQuestions/:ansStatus/:langStatus/:lang1/:lang2 (Path)

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |ansStatus|String|질의응답 관련 3개의 탭 중 1개를 선택한 상태: /n(답변 전: "before", 답변 완료: "done")|O|
    |langStatus|String|담당언어 관련 3개의 탭 중 1개를 선택한 상태: (ALL: "0", 담당언어1: "1", 담당언어2: "2")|O|
    |lang1|String|자신의 담당언어1|O|
    |lang2|String|자신의 담당언어2|O|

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