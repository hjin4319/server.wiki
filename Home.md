> # baseURL 
    http://ec2-13-124-216-105.ap-northeast-2.compute.amazonaws.com:3000

> # API LIST
* 유저관리 
 
    |url|method|기능|
    |:---:|:---:|:---:|
    |/user/join|POST|[회원가입](https://github.com/hjin4319/server/wiki/%5BUser%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|
    |/user/login|POST|[로그인](https://github.com/hjin4319/server/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|

* [홈] 시간표/담당 언어/답변 전 질문개수  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/home/timetable|GET|[시간표](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EC%8B%9C%EA%B0%84%ED%91%9C)|
    |/home/language|POST|[담당언어1, 2 업데이트](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-2-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)|
    |/home/language/:userId|GET|[담당언어1, 2 가져오기](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-2-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|
    |/home/beforeAns|GET|[답변 전 질문개수](https://github.com/hjin4319/server/wiki/%5BHome%5D-%EB%8B%B5%EB%B3%80-%EC%A0%84-%EC%A7%88%EB%AC%B8%EA%B0%9C%EC%88%98)|

* [공지사항] 공지사항  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/notice/adviser|GET|[어드바이저 공지사항 (목록)](https://github.com/hjin4319/server/wiki/%5BNotice%5D-%EC%96%B4%EB%93%9C%EB%B0%94%EC%9D%B4%EC%A0%80-%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-(%EB%AA%A9%EB%A1%9D))|
    |/notice/student|GET|[학생 관련 공지사항 (목록)](https://github.com/hjin4319/server/wiki/%5BNotice%5D-%ED%95%99%EC%83%9D-%EA%B4%80%EB%A0%A8-%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-(%EB%AA%A9%EB%A1%9D))| 
    |/notice/student/write|POST|[학생 관련 공지사항 글쓰기](https://github.com/hjin4319/server/wiki/%5BNotice%5D-%ED%95%99%EC%83%9D-%EA%B4%80%EB%A0%A8-%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EA%B8%80%EC%93%B0%EA%B8%B0)| 

* [답변 중]  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/questions/:lang|GET|[상단 탭에서 따라 필터링 (ALL, 담당언어1, 담당언어2)](https://github.com/hjin4319/server/wiki/%5BQuestions%5D-%EC%83%81%EB%8B%A8-%ED%83%AD%EC%97%90%EC%84%9C-%EB%94%B0%EB%9D%BC-%ED%95%84%ED%84%B0%EB%A7%81-(ALL,-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B42))|
    |/questions/chat/:questionId|GET|[채팅 리스트 불러오기](https://github.com/hjin4319/server/wiki/%5BQuestions%5D-%EC%B1%84%ED%8C%85-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)|
    |/questions/chat/write|POST|[채팅 쓰기 (입력)](https://github.com/hjin4319/server/wiki/%5BQuestions%5D-%EC%B1%84%ED%8C%85-%EC%93%B0%EA%B8%B0-(%EC%9E%85%EB%A0%A5))|


* [모든 질문]  

    |url|method|기능|
    |:---:|:---:|:---:|
    |/allQuestions/starFlag|POST|['답변 완료'에서의 별표 표시 Flag](https://github.com/hjin4319/server/wiki/%5BAllQuestions%5D-'%EB%8B%B5%EB%B3%80-%EC%99%84%EB%A3%8C'%EC%97%90%EC%84%9C%EC%9D%98-%EB%B3%84%ED%91%9C-%ED%91%9C%EC%8B%9C-Flag)|
    |/allQuestions/organizeFlag|POST|['자주 묻는 질문'에서의 답변 정리 필요, 답변 정리 완료 Flag](https://github.com/hjin4319/server/wiki/%5BAllQuestions%5D-'%EC%9E%90%EC%A3%BC-%EB%AC%BB%EB%8A%94-%EC%A7%88%EB%AC%B8'%EC%97%90%EC%84%9C%EC%9D%98-%EB%8B%B5%EB%B3%80-%EC%A0%95%EB%A6%AC-%ED%95%84%EC%9A%94,--%EB%8B%B5%EB%B3%80-%EC%A0%95%EB%A6%AC-%EC%99%84%EB%A3%8C-Flag)|
    |/allQuestions/:ansStatus/:langStatus/:lang1/:lang2|GET|['답변 전, 답변 완료, 자주 묻는 질문'탭과 'ALL, 담당언어1, 담당언어2'탭에 의해 2중 필터링된 질문 리스트 가져오기](https://github.com/hjin4319/server/wiki/%5BAllQuestions%5D-'%EB%8B%B5%EB%B3%80-%EC%A0%84,-%EB%8B%B5%EB%B3%80-%EC%99%84%EB%A3%8C,-%EC%9E%90%EC%A3%BC-%EB%AC%BB%EB%8A%94-%EC%A7%88%EB%AC%B8'%ED%83%AD%EA%B3%BC-'ALL,-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B41,-%EB%8B%B4%EB%8B%B9%EC%96%B8%EC%96%B42'%ED%83%AD%EC%97%90-%EC%9D%98%ED%95%B4-2%EC%A4%91-%ED%95%84%ED%84%B0%EB%A7%81%EB%90%9C-%EC%A7%88%EB%AC%B8-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)|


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

* 시간표

* 담당언어1, 2

    |status|message|설명|
    |:---:|:---:|:---:|
    |202|담당언어 업데이트 오류.|담당언어1, 2 POST 실패|
    |204|불러오기 오류가 발생했습니다.|학번(userId)으로 테이블 조회 실패|


* 답변 전 질문개수

* 어드바이저 공지사항

* 학생 관련 공지사항