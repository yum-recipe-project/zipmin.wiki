### 공통

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**헤더**
  * 로그인시 사용자 닉네임 · 마이페이지 · 로그아웃 표시
  * 비로그인 시 로그인 · 회원가입 표시
  * 닉네임 클릭 시 사용자의 프로필 표시
  * 추천 키친가이드 게시물 자동 순환
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**홈**
  * 메인 배너에서 시간대에 따라 룰렛으로 랜덤 메뉴 추천
  * 카테고리로 레시피 검색
  * 인기 레시피 랭킹 조회
  * 인기 키친가이드 랭킹 조회
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center"> <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 대시보드**

<br/>

### 회원

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**로그인**
  * 일반 로그인
  * OAuth2 소셜 로그인
  * Spring Security 기반 인증 및 인가와 JWT 기반 토큰 관리
  * 아이디 저장
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**회원가입**
  * 이름 · 휴대폰 번호 · 아이디 · 비밀번호 · 닉네임 · 이메일을 포함한 회원가입
  * 아이디 중복 확인 및 형식 유효성 검사
  * 비밀번호 재입력 일치 여부 확인 및 형식 유효성 검사
  * 닉네임 랜덤 생성
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**아이디 · 비밀번호 찾기**
  * 이름 · 휴대폰 번호를 통한 아이디 찾기
  * 아이디 · 이메일을 통한 비밀번호 찾기
  * SMTP로 이메일 인증 및 링크 전송을 통한 비밀번호 재설정
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 회원 정보 관리**
  * 이름 · 휴대폰 번호 · 아이디 · 비밀번호 · 닉네임 · 이메일을 포함한 기본 정보 표시
  * 기존 정보를 기반으로 회원 정보 수정
  * 비밀번호 확인
  * 비밀번호 변경
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 프로필 정보 관리**
  * 프로필 이미지 · 닉네임 · 소개 · 링크 등 프로필 정보 표시
  * 기존 정보를 기반으로 프로필 정보 수정
  * 해당 사용자의 레시피 목록 표시
  * 해당 사용자의 쿠킹클래스 목록 표시
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**팔로워 · 팔로잉 관리**
  * 닉네임 · 프로필 이미지 · 소개 · 총 개수를 포함한 팔로워 및 팔로잉 목록 표시
  * 팔로우 및 언팔로우
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 로그인**
  * 관리자 권한 로그인
  * 아이디 저장
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 회원 관리**
  * 번호 · 아이디 · 이름 · 닉네임 · 휴대폰 번호 · 이메일 · 권한 · 총 개수를 포함한 회원 목록 표시
  * 아이디 · 이름 · 닉네임 기반 키워드 검색
  * 번호순 · 아이디순 · 이름순 · 권한순 정렬
  * Spring Data JPA Page 기반 페이징 처리
  * 권한 기반 회원 정보 수정
  * 권한 기반 회원 정보 삭제
  * 총관리자 권한의 관리자 생성

<br/>

### 레시피

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**레시피 목록**
  * 레시피명 · 이미지 · 난이도 · 조리 시간 · 맵기 · 별점 평균 · 총 개수를 포함한 레시피 목록 표시
  * 레시피명 기반 키워드 검색
  * 다중 카테고리 설정 및 목록 조회
  * 최신순 · 인기순 · 별점순 정렬
  * Spring Data JPA Page 기반 페이징 처리
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;레시피 상세
  * 제목 · 소개 · 난이도 · 조리 시간 · 맵기 · 재료 · 조리 순서 · 주의사항 등 레시피 상세 정보 표시
  * 카테고리를 표시하고 클릭 시 카테고리별 레시피 검색
  * 설정한 인분 수에 따른 재료량 자동 계산
  * 조리 방법에서 이미지 토글
  * 레시피 출력
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**레시피 상세**
  * 레시피 저장 및 신고
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**레시피 작성**
  * 제목 · 이미지 · 소개 · 난이도 · 조리 시간 · 맵기 · 재료 · 조리 순서 · 주의사항 등을 포함한 레시피 작성
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 작성한 레시피**
  * 레시피 삭제
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 저장한 레시피**
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 레시피 관리**
  * 번호 · 제목 · 작성자 · 작성일 · 별점 · 좋아요수 · 댓글수 · 신고수 · 총 개수를 포함한 레시피 목록 표시
  * 제목 기반 키워드 검색
  * 번호순 · 제목순 · 작성일순 · 별점순 · 좋아요순 · 댓글순 · 신고순 정렬
  * Spring Data JPA Page 기반 페이징 처리
  * 신고수 클릭 시 해당 댓글의 신고 사유 · 신고자 목록 표시
  * 레시피 삭제
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 레시피 관리**
  * 레시피 제목 클릭 시 상세 정보 조회

<br/>

### 키친가이드

* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;****
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;****


* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;****
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;****



