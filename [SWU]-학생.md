> # baseURL 
    http://ec2-13-124-216-105.ap-northeast-2.compute.amazonaws.com:3001

> # API LIST
* 유저관리 
 
    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/join|POST|[회원가입](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BUser%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|
    |/user/login|POST|[로그인](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

* [홈]   

    |url|method|기능|
    |:---:|:---:|:---:|
    |/home/notice/adviser|GET|[어드바이저 공지사항 가져오기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BHome%5D-%EC%96%B4%EB%93%9C%EB%B0%94%EC%9D%B4%EC%A0%80-%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|
    |/home/notice/lesson|GET|[과목별 공지사항 가져오기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BHome%5D-%EA%B3%BC%EB%AA%A9%EB%B3%84-%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|
    |/home/timetable|GET|[시간표](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BHome%5D-%EC%8B%9C%EA%B0%84%ED%91%9C)|

* [질의응답 중] 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/question/myList/:userId|GET|[자신의 질문 목록 가져오기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BQuestion%5D-%EC%9E%90%EC%8B%A0%EC%9D%98-%EC%A7%88%EB%AC%B8-%EB%AA%A9%EB%A1%9D-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|
    |/question/myChat/:questionId|GET|[자신의 채팅 내역 가져오기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BQuestion%5D-%EC%9E%90%EC%8B%A0%EC%9D%98-%EC%B1%84%ED%8C%85-%EB%82%B4%EC%97%AD-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|

* [질문하기] 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/write/myQuestion|POST|[질문 작성하기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BHome%5D-%EC%A7%88%EB%AC%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)|

* [자주 묻는 질문] 

    |url|method|기능|
    |:---:|:---:|:---:|
    |/faq/list|GET|[선택과목에 따른 질문목록 가져오기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BFAQ%5D-%EC%84%A0%ED%83%9D%EA%B3%BC%EB%AA%A9%EC%97%90-%EB%94%B0%EB%A5%B8-%EC%A7%88%EB%AC%B8%EB%AA%A9%EB%A1%9D-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|
    |/faq/clipFlag|POST|[북마크 표시 Flag로 [마이페이지]의 '스크랩'으로 넘기기](https://github.com/hjin4319/server/wiki/%5B%ED%95%99%EC%83%9Dver.%5D%5BFAQ%5D-%EB%B6%81%EB%A7%88%ED%81%AC-%ED%91%9C%EC%8B%9C-Flag%EB%A1%9C-%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D%EC%9D%98-'%EC%8A%A4%ED%81%AC%EB%9E%A9'%EC%9C%BC%EB%A1%9C-%EB%84%98%EA%B8%B0%EA%B8%B0)|

* [마이페이지] 

    |url|method|기능|
    |:---:|:---:|:---:|
    |//|GET|[마이페이지]에서 질의응답 상태('답변 전'or'답변 완료') 및 담당언어로 2중 필터링된 질문 리스트 가져오기|
    |//|GET|'스크랩'의 질문 리스트 가져오기|
