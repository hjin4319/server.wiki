> # baseURL 
    http://ec2-13-124-216-105.ap-northeast-2.compute.amazonaws.com:3001

> # API LIST
* 유저관리 
 
    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/join|POST|[회원가입](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BUser%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|
    |/user/login|POST|[로그인](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

* [홈] 공지사항/수강과목/시간표  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/home/subject|POST|[공지사항 가져오기](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-2-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)|
    |/home/subject|POST|[수강과목 업데이트](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-2-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)|
    |/home/subject/:userId|GET|[수강과목 가져오기](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-2-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|
    |/home/timetable|GET|[시간표](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BHome%5D-%EC%8B%9C%EA%B0%84%ED%91%9C)|