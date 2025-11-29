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
| 1 | id | number | Y | P | | 아이디 (기본키) | | 일련번호 |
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

<br/><br/>

### USERS 테이블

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
> • USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 USER_ACCOUNT 테이블의 레코드가 모두 삭제된다.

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
> • USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 PASSWORD_TOKEN 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### FRIDGE 테이블

* **테이블명** : FRIDGE
* **설명** :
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
> • USERS 테이블의 레코드 삭제 시 해당 레코드를 참조하고 있는 FRIDGE 테이블의 레코드가 모두 삭제된다.

<br/><br/>

### USER_FRIDGE 테이블

* **테이블명** : USER_FRIDGE
* **설명** : 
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
> 

<br/><br/>

### FRIDGE_MEMO 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |

<br/><br/>

### RECIPE 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### RECIPE_CATEGORY 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### RECIPE_STOCK 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### RECIPE_STEP 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### GUIDE 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### CHOMP 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### VOTE_CHOICE 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### VOTE_RECORD 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### COMMENT 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### REVIEW 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### LIKES 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### REPORT 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### CLASSES 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### CLASS_TARGET 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### CLASS_TOTOR 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### CLASS_SCHEDULE 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### CLASS_APPLY 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### FUND 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |


<br/><br/>

### WITHDRAW 테이블

* **테이블명** :
* **설명** : 
* **작성일** : 2025.03.03
* **작성자** : 정하림

| No | Column Name | Data Type | NN | Key | Default | Description |
|:--:|--|--|:--:|:--:|:--:|--|
| 1 | id | number | Y | P | | 일련번호 |
| 2 |  | varchar2() |  | | | |