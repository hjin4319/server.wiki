> # '자주 묻는 질문'에서의 답변 정리 필요,  답변 정리 완료 Flag
    POST /allQuestions/starFlag

* Request Body (from-data) 

    |name|type|description|required|
    |:---:|:---:|:---:|:---:|
    |questionId|String|질문 게시글 고유 번호|O|
    |organizeFlag|Boolean|답변 정리 필요, 완료 Flag (공지 작성 화면으로 넘어감: true, 공지 작성 화면으로 넘어가지 않음: false)|O|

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
    "message": "자주 묻는 질문의 답변 정리 필요, 완료 업데이트 성공.",
    "data": {
        "token": null
    }
}
~~~
