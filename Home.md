> # baseURL 
    http://ec2-13-124-216-105.ap-northeast-2.compute.amazonaws.com:3000

> # API LIST
* 유저관리 
 
    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/join|POST|[회원가입](https://github.com/hjin4319/server/wiki/%5BUser%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|
    |/user/login|POST|[로그인](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|
    |/user/language|POST|[담당언어1, 2](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|
    |/user/login|POST|[로그인](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

* 시간표 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/timetable|GET|[시간표](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EC%8B%9C%EA%B0%84%ED%91%9C)|

* 언어/답변개수  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/language|POST|[담당언어1, 2](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|
    |/user/beforeAns1|GET|[답변 전 질문개수(담당언어1)](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|
    |/user/beforeAns2|GET|[답변 전 질문개수(담당언어2)](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

* 공지사항/글  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/notice|GET|[공지사항](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

> # 에러코드
* 공통 

    |status|message|설명|
    |:---:|:---:|:---:|
    |404|에러가 발생했습니다.||

* 회원가입

* 로그인

    |status|message|설명|
    |:---:|:---:|:---:|
    |204|존재하지 않는 계정입니다.||
    |204|비밀번호가 일치하지 않습니다.||
    