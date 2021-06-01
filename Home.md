> # baseURL 
    http://ec2-13-124-216-105.ap-northeast-2.compute.amazonaws.com:3000

> # API LIST
* 유저관리 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/join|POST|[회원가입](https://github.com/hjin4319/server/wiki/%5BUser%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|
    |/user/login|POST|[로그인](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

* 시간표 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/timetable|GET|[시간표](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EC%8B%9C%EA%B0%84%ED%91%9C)|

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
    