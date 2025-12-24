### 문서 이력 관리

| 버전 | 작성일 | 작성자 | 변경 내용 |
|:--:|:--:|:--:|--|
| 1.0 | 2025.03.03 | 정하림 | 최초 작성 |
| 1.1 | 2025.03.13 | 부다영 | 최초 작성 |
| 2.0 | 2025.05.23 | 정하림 | USERS 테이블에 id 컬럼 추가 및 기본키로 설정 |
| 2.1 | 2025.05.23 | 정하림 | USERS 테이블의 password 컬럼을 NULL 허용으로 변경 |
| 2.2 | 2025.05.23 | 정하림 | USERS 테이블을 참조하는 테이블의 user_id 컬럼의 자료형을 number로 변경 |
| 2.3 | 2025.06.06 | 정하림 | USERS 테이블에 provider 컬럼 추가 |
| 2.4 | 2025.06.06 | 정하림 | USERS 테이블에 provider_id 컬럼 추가 |
| 2.5 | 2025.06.06 | 정하림 | USERS 테이블에 refresh 컬럼 추가 |
| 2.6 | 2025.06.06 | 정하림 | USERS 테이블에 expiration 컬럼 추가 |
| 3.0 | 2025.07.20 | 정하림 | FRIDGE 테이블 생성 |
| 3.1 | 2025.07.20 | 정하림 | RECIPE_STEP 테이블에 image 컬럼 크기 변경 |
| 4.0 | 2025.08.13 | 정하림 | CLASSES 테이블 재정의 |
| 4.1 | 2025.08.13 | 정하림 | CLASSES_TUTOR 테이블 생성 |
| 5.0 | 2025.08.13 | 정하림 | CHOMP 테이블 재정의 |
| 5.1 | 2025.08.13 | 정하림 | CHOMP_VOTE 테이블 삭제 |
| 5.2 | 2025.08.13 | 정하림 | CHOMP_MEGAZINE 테이블 삭제 |
| 5.3 | 2025.08.13 | 정하림 | CHOMP_EVENT 테이블 삭제 |
| 5.4 | 2025.08.13 | 정하림 | CHOMP_VOTE_OPTION 테이블을 VOTE_CHOICE 테이블로 테이블명 변경 |
| 5.5 | 2025.08.13 | 정하림 | CHOMP_VOTE_RECORD 테이블을 VOTE_RECORD 테이블로 테이블명 변경 |
| 5.6 | 2025.08.13 | 정하림 | USERS 테이블의 email 컬럼 크기 변경 |
| 6.0 | 2025.09.08 | 정하림 | USER_FRIDGE 테이블 생성 |
| 7.0 | 2025.10.09 | 정하림 | PASSWORD_TOKEN 테이블 생성 |
| 7.1 | 2025.10.09 | 정하림 | USERS 테이블의 link 컬럼 추가 |
| 8.0 | 2025.10.13 | 부다영 | FRIDGE_MEMO 테이블 생성 |
| 8.1 | 2025.10.13 | 부다영 | FUND 테이블의 참조키 자료형을 number로 변경 |
| 9.0 | 2025.10.13 | 부다영 | WITHDRAW 테이블 생성 |
| 9.1 | 2025.12.24 | 정하림 | RECIPE 테이블의 image, introduce 컬럼 크기 변경 |

<br/><br/><br/>

### USERS 테이블

* **테이블명** : USERS
* **설명** : 관리자와 일반 회원의 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 아이디 (기본키) | | 일련번호 |
| 2 | username | varchar2(50) | Y | U | | 아이디 |
| 3 | password | varchar2(200) | N | | | 비밀번호 |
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
| 15 | provider | varchar2(100) | N | | | 소셜 로그인 제공자 |
| 16 | provider_id | varchar2(100) | N | | | 소셜 로그인 아이디 |
| 17 | refresh | varchar2(1000) | N | | | 리프레시 토큰 |
| 18 | expiration | varchar2(100) | N | | | 토큰 만료일 |

> **비고**&nbsp;&nbsp;관리자와 일반 회원의 정보를 저장하는 테이블이며 각각 ROLE_ADMIN, ROLE_USER 권한을 가진다.

<br/><br/>

### USER_ACCOUNT 테이블

* **테이블명** : USER_ACCOUNT
* **설명** : 일반 사용자의 계좌 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 |  id | number| Y | P | | 일련번호 |
| 2 | bank | varchar2(100) | Y | | | 은행명 |
| 3 | accountnum| varchar2(30) | Y | | | 계좌 번호 |
| 4 | name | varchar2(30) | Y | | | 예금주 |
| 5 | user_id | nunber | Y | F | | 사용자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 USER_ACCOUNT 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### PASSWORD_TOKEN 테이블

* **테이블명** : PASSWORD_TOKEN
* **설명** : 
* **작성일** : 
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | token | varchar2(64) | Y | | | 토큰 |
| 3 | expires_at | date | Y | | | 만료일 |
| 4 | user_id | number | Y | F | | 사용자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 PASSWORD_TOKEN 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### FRIDGE 테이블

* **테이블명** : FRIDGE
* **설명** : 냉장고 재료 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | image | varchar2(300) | N | | | 이미지 |
| 3 | name | varchar2(300) | Y | | | 이름 |
| 4 | category | varchar2(50) | N | | | 카테고리 |
| 5 | zone | varchar2(300) | Y | | | 보관 장소 |
| 6 | user_id | number | Y | F | | 사용자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 FRIDGE 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### USER_FRIDGE 테이블

* **테이블명** : USER_FRIDGE
* **설명** : 일반 사용자가 냉장고에 등록한 재료 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | amount | number | N | | | 양 |
| 3 | unit | varchar2(30) | N | | | 단위 |
| 4 | expdate | date | N | | | 만료일 |
| 5 | fridge_id | number | Y | F | | 냉장고 (FRIDGE 테이블 참조) |
| 6 | user_id | number | Y | F | | 사용자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;FRIDGE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 USER_FRIDGE 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 USER_FRIDGE 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### FRIDGE_MEMO 테이블

* **테이블명** : FRIDGE_MEMO
* **설명** : 사용자가 장보기 메모에 등록한 정보를 저장한 테이블
* **작성일** : 2025.09.29
* **작성자** : 부다영

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | name | varchar2(50) | Y | | | 이름 |
| 3 | amount | number | N | | | 양 |
| 4 | unit | varchar2(30) | N | | | 단위 |
| 5 | note | varchar2(300) | N | | | 비고 |
| 6 | user_id | number | Y | F | | 사용자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 FRIDGE_MEMO 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### RECIPE 테이블

* **테이블명** : RECIPE
* **설명** : 레시피의 기본 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | image | varchar2(200) | Y | | | 이미지 |
| 3 | title | varchar2(500) | Y | | | 제목 |
| 4 | introduce | varchar2(2000) | Y | | | 소개 |
| 5 | postdate | date | Y | | sysdate | 작성일 |
| 6 | cooklevel | varchar2(30) | Y | | | 조리 난이도 |
| 7 | cooktime | varchar2(30) | Y | | | 조리 시간 |
| 8 | spicy | varchar2(30) | Y | | | 맵기 정도 |
| 9 | portion | varchar2(30) | Y | | | 인분 |
| 10 | tip | varchar2(300) | N | | | 팁 |
| 11 | user_id | number | Y | F | | 작성자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 RECIPE 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;좋아요 수는 별도의 컬럼을 생성하지 않고 LIKES 테이블에서 알아낸다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;댓글 수는 별도의 컬럼을 생성하지 않고 COMMENT 테이블에서 알아낸다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;리뷰 수는 별도의 컬럼을 생성하지 않고 REVIEW 테이블에서 알아낸다.

<br/><br/>

### RECIPE_CATEGORY 테이블

* **테이블명** : RECIPE_CATEGORY
* **설명** : 레시피의 카테고리 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | type | varchar2(15) | Y | | | 타입 |
| 3 | tag | varchar2(50) | Y | | | 태그 내용 |
| 4 | recipe_id | number | Y | F | | 레시피 (RECIPE 테이블 참조) |

> **비고**&nbsp;&nbsp;RECIPE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 RECIPE_CATEGORY 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### RECIPE_STOCK 테이블

* **테이블명** : RECIPE_STOCK
* **설명** : 레시피의 재료 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | name | varchar2(50) | Y | | | 이름 |
| 3 | amount | number | Y | | | 양 |
| 4 | unit | varchar2(30) | Y | | | 단위 |
| 5 | note | varchar2(300) | N | | | 비고 |
| 6 | recipe_id | number | Y | F | | 레시피 (RECIPE 테이블 참조) |

> **비고**&nbsp;&nbsp;RECIPE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 RECIPE_STOCK 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### RECIPE_STEP 테이블

* **테이블명** : RECIPE_STEP
* **설명** : 레시피의 조리 과정을 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | image | varchar2(100) | N | | | 이미지 |
| 3 | content | varchar2(2000) | Y | | | 내용 |
| 4 | recipe_id | number | N | F | | 레시피 (RECIPE 테이블 참조) |

> **비고**&nbsp;&nbsp;RECIPE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 RECIPE_STEP 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### GUIDE 테이블

* **테이블명** : GUIDE
* **설명** : 키친 가이드의 게시글 정보를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | title | varchar2(300) | Y | | | 제목 |
| 3 | subtitle | varchar2(300) | Y | | | 부제목 |
| 4 | category | varchar2(100) | Y | | | 카테고리 |
| 5 | postdate | date | Y | | sysdate | 작성일 |
| 6 | content | varchar2(1000) | Y | | | 내용 |
| 7 | user_id | number | Y | F | | 작성자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 GUIDE 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;좋아요 수와 댓글 수는 별도의 컬럼을 생성하지 않고 LIKES 테이블과 COMMENT 테이블에서 알아낸다.

<br/><br/>

### CHOMP 테이블

* **테이블명** : CHOMP
* **설명** : 쩝쩝박사의 게시물 정보를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | title | varchar2(100) | Y | | | 제목 |
| 3 | opendate | date | N | | | 시작일 |
| 4 | closedate | date | Y | | | 종료일 |
| 5 | content | varchar2(1000) | N | | | 내용 |
| 6 | image | varchar2(500) | N | | | 이미지 |
| 7 | category | varchar2(30) | Y | | | 카테고리 |
| 8 | user_id | number | Y | F | | 작성자(USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CHOMP 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### VOTE_CHOICE 테이블

* **테이블명** : VOTE_CHOICE
* **설명** : 투표 게시물의 옵션을 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | choice | varchar2(100) | Y | | | 옵션 |
| 3 | chomp_id | number | Y | F | | 투표 (CHOMP 테이블 참조) |

> **비고**&nbsp;&nbsp;CHOMP 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 VOTE_CHOICE 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### VOTE_RECORD 테이블

* **테이블명** : VOTE_RECORD
* **설명** : 투표 게시물의 투표 결과를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | chomp_id | number | Y | F | | 투표 (CHOMP 테이블 참조) |
| 3 | user_id | number | N | F | | 사용자 (USER 테이블 참조) |
| 4 | choice_id | number | Y | F | | 옵션 (VOTE_CHOICE 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 VOTE_RECORD 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VOTE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 VOTE_RECORD 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VOTE_CHOICE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 VOTE_RECORD 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### COMMENTS 테이블

* **테이블명** : COMMENTS
* **설명** : 레시피와 키친가이드와 쩝쩝박사 게시판의 댓글을 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | comm_id | number | N | F | | 댓글 (COMMENTS 테이블 참조) |
| 3 | postdate | date | Y | | sysdate | 작성일 |
| 4 | content | varchar2(2000) | Y | | | 내용 |
| 5 | tablename | varchar2(100) | Y | | | 테이블 이름 |
| 6 | recodenum | number | Y | | | 테이블 일련번호 |
| 7 | user_id | number | Y | F | | 작성자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;COMMENTS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 COMMENTS 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;좋아요 수는 별도의 컬럼을 생성하지 않고 LIKES 테이블에서 알아낸다.

<br/><br/>

### REVIEW 테이블

* **테이블명** : REVIEW
* **설명** : 레시피의 리뷰를 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | postdate | date | Y | | sysdate | 작성일 |
| 3 | score | number | Y | | | 별점 |
| 4 | content | varchar2(2000) | Y | | | 내용 |
| 5 | recipe_id | number | Y | F | | 레시피 (RECIPE 테이블 참조) |
| 6 | user_id | number | Y | F | | 작성자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;좋아요 수는 별도의 컬럼을 생성하지 않고 LIKES 테이블에서 알아낸다.

<br/><br/>

### LIKES 테이블

* **테이블명** : LIKES
* **설명** : 좋아요 표시 내역을 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | user_id | number | N | F | | 사용자 (USERS 테이블 참조) |
| 3 | tablename | varchar2(15) | Y | | | 테이블 이름 |
| 4 | recodenum | number | Y | | | 테이블 일련번호 |

> **비고**&nbsp;&nbsp;특정 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 LIKES 테이블의 레코드를 모두 수동으로 삭제한다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 LIKES 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### REPORT 테이블

* **테이블명** : REPORT
* **설명** : 신고 내역을 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | user_id | number | N | F | | 사용자 (USERS 테이블 참조) |
| 3 | tablename | varchar2(15) | Y | | | 테이블 이름 |
| 4 | recodenum | number | Y | | | 테이블 일련번호 |
| 5 | reason | varchar2(50) | Y | | | 신고 사유 |

> **비고**&nbsp;&nbsp;특정 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 REPORT 테이블의 레코드를 모두 수동으로 삭제한다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 REPORT 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### CLASSES 테이블

* **테이블명** : CLASSES
* **설명** : 쿠킹클래스의 기본 정보를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | title | varchar2(200) | Y | | | 제목 |
| 3 | category | varchar2(50) | Y | | | 카테고리 |
| 4 | image | varchar2(200) | Y | | | 이미지 |
| 5 | introduce | varchar2(1000) | Y | | | 소개 |
| 6 | place | varchar2(100) | Y | | | 장소 |
| 7 | postdate | date | Y | | sysdate | 작성일 |
| 8 | eventdate | date | Y | | | 행사일 |
| 9 | starttime | date | Y | | | 시작 시간 |
| 10 | endtime | date | Y | | | 종료 시간 |
| 11 | noticedate | date | Y | | | 선정 발표일 |
| 12 | headcount | number | Y | | | 모집 인원 |
| 13 | need | varchar2(200) | Y | | | 준비물 |
| 14 | approval | number | N | | 0 | 승인 여부 |
| 15 | user_id | number | Y | F | | 작성자 (USER 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CLASSES 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### CLASS_TARGET 테이블

* **테이블명** : CLASS_TARGET
* **설명** : 쿠킹클래스의 교육 대상 정보를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | content | varchar2(100) | Y | | | 내용 |
| 3 | class_id | number | Y | | | 클래스 (CLASSES 테이블 참조) |

> **비고**&nbsp;&nbsp;CLASSES 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CLASS_TARGET 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### CLASS_TUTOR 테이블

* **테이블명** : CLASS_TUTOR
* **설명** : 쿠킹클래스의 강사 정보를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | image | varchar2(300) | Y | | | 이미지 |
| 3 | name | varchar2(30) | Y | | | 이름 |
| 4 | career | varchar2(100) | Y | | | 경력 |
| 5 | class_id | number | Y | F | | 클래스 (CLASSES 테이블 참조) |

> **비고**&nbsp;&nbsp;CLASSES 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CLASS_TUTOR 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### CLASS_SCHEDULE 테이블

* **테이블명** : CLASS_SCHEDULE
* **설명** : 쿠킹클래스의 강의 일정 정보를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | starttime | date | Y | | | 시작 시간 |
| 3 | endtime | date | Y | | | 종료 시간 |
| 4 | title | varchar2(100) | N | | | 재목 |
| 5 | class_id | number | Y | F | | 클래스 (CLASSES 테이블 참조) |

> **비고**&nbsp;&nbsp;CLASSES 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CLASS_SCHEDULE 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### CLASS_APPLY 테이블

* **테이블명** : CLASS_APPLY
* **설명** : 쿠킹클래스의 신청 정보를 저장하는 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | applydate | date | N | | sysdate | 신청일 |
| 3 | reason | varchar2(1000) | Y | | | 신청 동기 |
| 4 | question | varchar2(1000) | N | | | 질문 |
| 5 | selected | number(1) | N | | 2 | 선정 여부 |
| 6 | attend | number(1) | N | | 2 | 출석 여부 |
| 7 | user_id | number | Y | F | | 신청자 (USERS 테이블 참조) |
| 8 | class_id | number | Y | F | | 클래스 (CLASSES 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CLASS_APPLY 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CLASSES 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 CLASS_APPLY 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### FUND 테이블

* **테이블명** : FUND
* **설명** : 후원 내역을 저장한 테이블
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | funder_id | number | N | F | | 후원자 (USERS 테이블 참조) |
| 3 | fundee_id | number | N | F | | 피후원자 (USERS 테이블 참조) |
| 4 | recipe_id | number | N | F | | 레시피 (RECIPE 테이블 참조) |
| 5 | point | number | Y | | | 포인트 |
| 6 | funddate | date | Y | | sysdate | 후원일 |
| 7 | status | number | Y | | 0 | 정산 여부 |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 FUND 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RECIPE 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 FUND 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### WITHDRAW 테이블

* **테이블명** : WITHDRAW
* **설명** : 후원받은 포인트를 출금 신청한 정보를 저장한 테이블
* **작성일** : 2025.10.13 
* **작성자** : 부다영

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 | user_id | number | Y | F | | 사용자 (USERS 테이블 참조) |
| 3 | account_id | number | Y | F | | 계좌 정보 (USER_ACCOUNT 테이블 참조) |
| 4 | request_point | number | Y | | | 출금 신청 포인트 값 |
| 5 | request_date | date | Y | | sysdate | 출금 신청 날짜 |
| 6 | status | number | Y | | 0 | 출금 여부 |
| 7 | complete_date | date | N | | | 출금 완료 날짜 |
| 8 | admin_id | number | N | F | | 관리자 (USERS 테이블 참조) |

> **비고**&nbsp;&nbsp;USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 WITHDRAW 테이블의 레코드가 모두 삭제된다.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USER_ACCOUNT 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 WITHDRAW 테이블의 레코드가 모두 삭제된다.