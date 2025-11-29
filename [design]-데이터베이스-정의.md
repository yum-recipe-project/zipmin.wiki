### 문서 이력 관리

| 버전 | 작성일 | 작성자 | 변경 내용 |
|:--:|:--:|:--:|--|
| 1.0 | 2025.03.03 | 정하림 | 문서 생성 |
| 1.1 | 2025.03.13 | 정하림 | 요구사항 작성 |

<br/><br/>

### USERS 테이블

* **테이블명** : USERS
* **설명** : 관리자와 일반 회원의 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 아이디 (기본키) | | 일련번호 (기본키) |
| 2 | username | varchar2(50) | Y | U | | |
| 3 | password | varchar2(200) | Y | | | 비밀번호 |
| 4 | name | varchar2(30) | Y | | | 이름 |
| 5 | nickname | varchar2(100) | Y | | | 닉네임 |
| 6 | tel | varchar2(15) | N | | | 전화번호 |
| 7 | email | varchar2(50) | N  | | | 이메일 |
| 8 | avatar | varchar2(200) | N  | | | 프로필 사진 |
| 9 | introduce | varchar2(2000) | N | | | 소개 |
| 10 | link | varchar2(300) | N | | | 링크 |
| 11 | point | number | Y | | 0 | 포인트 |
| 12 | revenue | number | Y | | 0 | 받은 포인트 |
| 13 | role | varchar2(20) | Y | | | 권한 |
| 14 | enable | number(1) | Y | | 1 | 활성화 여부 |
| 15 | provider | varchar2(100) | N | | | |
| 16 | provider_id | varchar2(100) | N | | | |
| 17 | refresh | varchar2(1000) | N | | | |
| 18 | expiration | varchar2(100) | N | | | |







