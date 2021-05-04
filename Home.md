> # baseURL 
    http://ec2-13-124-216-105.ap-northeast-2.compute.amazonaws.com:3000

> # API LIST
* 유저관리 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/join|POST|회원가입|
    |/user/login|POST|로그인|

> # 에러코드
* 공통 

    |status|message|설명|
    |:---:|:---:|:---:|
    |404|에러가 발생했습니다||

* 회원가입

* 로그인

    |status|message|설명|
    |:---:|:---:|:---:|
    |204|존재하지 않는 계정입니다!||
    |204|비밀번호가 틀렸습니다!||
    