> # '답변 완료'에서의 별표 표시 Flag
    POST /allQuestions/starFlag

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |questionId|String|질문 게시글 고유 번호|O|
    |starFlag|Boolean|별표 Flag ('자주 묻는 질문'으로 넘어감: true, '자주 묻는 질문'으로 넘어가지 않음: false)|O|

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
    "message": "'답변 완료'의 별표 표시 업데이트 성공.",
    "data": {
        "token": null
    }
}
~~~
