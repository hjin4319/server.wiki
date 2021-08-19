> # 북마크 표시 Flag로 [마이페이지]의 '스크랩'으로 넘기기
    POST /faq/clipFlag

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |questionId|String|질문 게시글 고유 번호|O|
    |clipFlag|Boolean|별표 Flag ('스크랩'으로 넘어감: true, '스크랩'으로 넘어가지 않음: false)|O|

* Response 

    |name|type|description|
    |:---:|:---:|:---:|
    |status|Int||
    |success|Boolean||
    |message|String||
    |data|Data||

* Data
* Sample
~~~
{
    "status": 200,
    "success": true,
    "message": "스크랩 업데이트 성공.",
    "data": {
        "token": null
    }
}
~~~