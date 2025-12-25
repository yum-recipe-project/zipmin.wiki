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
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**레시피 상세**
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
   * 레시피명 · 이미지 · 난이도 · 조리 시간 · 맵기 · 별점 평균을 포함해 사용자가 저장한 레시피 목록 표시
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

* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**키친가이드 목록**
  * 카테고리(전체 · 손질법 · 보관법 · 요리정보 · 기타정보) 기반 필터링
  * 최신순/인기순 정렬을 적용한 목록 조회
  * 스크랩 수 표시 및 목록에서 스크랩 상태 확인
  * Spring Data JPA Page 기반 페이징 처리
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**키친가이드 상세**
  * 제목 · 카테고리 · 내용 · 이미지 등 키친가이드 상세 정보 표시
  * 스크랩 기능(스크랩/스크랩 취소)
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 저장한 키친가이드**
  * 사용자가 스크랩한 키친가이드 목록 조회
  * 스크랩 취소 기능
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 키친가이드 관리**
  * 키친가이드 작성
  * 키친가이드 수정
  * 키친가이드 삭제

<br/>

### 쩝쩝박사

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**쩝쩝박사 목록**
  * 제목 · 이미지 · 카테고리 · 기간 · 상태 · 총 개수를 포함한 쩝쩝박사 목록 표시
  * 제목 기반 키워드 검색
  * 카테고리별 목록 조회
  * 최신순 · 오래된순 정렬
  * Spring Data JPA Page 기반 페이징 처리
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**투표 상세**
  * 제목 · 투표 기간 · 투표 옵션 · 참여자수 등 투표 상세 정보 표시
  * 기간 내 1회 참여 및 항목별 비율 계산
  * 마감 시 투표 불가 처리 및 기간 내 재투표
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**매거진 상세**
  * 제목 · 작성일 · 내용 · 작성자 등 매거진 상세 정보 표시
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**이벤트 상세**
  * 제목 · 이벤트 기간 · 내용 · 이미지 · 댓글수 등 이벤트 상세 정보 표시
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 쩝쩝박사 관리**
  * 번호 · 제목 · 카테고리 · 기간 · 상태 · 댓글수 · 참여자수 · 총 개수를 포함한 쩝쩝박사 목록 표시
  * 제목 기반 키워드 검색
  * 번호순 · 제목순 · 기간순 · 댓글순 · 참여자순 정렬
  * Spring Data JPA Page 기반 페이징 처리
  * 게시물 제목 클릭 시 상세 정보 표시
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 쩝쩝박사 투표 관리**
  * 제목 · 이미지 · 기간 · 투표 옵션을 포함한 투표 작성
  * 기존 데이터를 기반으로 투표 수정
  * 투표 삭제
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 쩝쩝박사 매거진 관리**
  * 제목 · 이미지 · 내용을 포함한 매거진 작성
  * 기존 데이터를 기반으로 매거진 수정
  * 매거진 삭제
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 쩝쩝박사 이벤트 관리**
  * 제목 · 이미지 · 기간 · 내용을 포함한 이벤트 작성
  * 기존 데이터를 기반으로 이벤트 수정
  * 이벤트 삭제

<br/>

### 쿠킹클래스

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**쿠킹클래스 목록**
  * 제목 · 이미지 · 기간 · 상태를 포함한 쩝쩝박사 목록 표시
  * 제목 기반 키워드 검색
  * 카테고리별 목록 조회
  * 모집중 · 마감 상태에 따른 정렬
  * Spring Data JPA Page 기반 페이징 처리
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**쿠킹클래스 상세**
  * 제목 · 이미지 · 시간 · 장소 · 준비물 · 소개 · 커리큘럼 · 강사 소개를 포함한 클래스 상세 정보 표시
  * 쿠킹클래스 신청
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**쿠킹클래스 신청**
  * 기간 내 1회 신청
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**쿠킹클래스 개설**
  * 제목 · 카테고리 · 장소 · 날짜 · 시간 · 모집 인원 · 마감일 등 기본 정보 입력 폼 구성
  * 커리큘럼 시간대 및 제목을 다중으로 추가/삭제할 수 있는 동적 입력 기능 구현
  * 입력 항목 검증 및 필수 값 체크 처리
  * 신청 버튼 클릭 시 쿠킹클래스 개설 신청 데이터 생성 기능 구현
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 신청한 쿠킹클래스 관리**
  * 제목 · 이미지 · 선정 여부 · 수업일정 · 선정발표일 · 총 개수를 포함한 신청한 클래스 목록 표시
  * 진행중 · 마감 상태에 따른 정렬
  * Spring Data JPA Page 기반 페이징 처리
  * 3회 이상 결석 시 3개월 신청 제한 규칙 적용
  * 기간 내 클래스 신청 취소
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 개설한 쿠킹클래스 관리**
  * 제목 · 이미지 · 승인 여부 · 수업일정 · 선정발표일 · 총 개수를 포함한 신청한 클래스 목록 표시
  * 진행중 · 마감 상태에 따른 정렬
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 쿠킹클래스 신청서 관리**
  * 신청자 · 신청 동기 · 질문 · 총 개수를 포함한 신청서 목록 표시
  * 선정 · 대기 상태에 따른 정렬
  * Spring Data JPA Page 기반 페이징 처리
  * 기간 내 승인 · 미선정 · 대기 등 선정 여부 변경
  * 선정된 신청자에 한해 기간 내 출석 · 결석 등 출석 여부 변경
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 쿠킹클래스 관리**
  * 번호 · 제목 · 카테고리 · 신청자 · 신청일 · 기간 · 상태 · 지원자수를 포함한 쿠킹클래스 목록 표시
  * 제목 기반 키워드 검색
  * 번호순 · 제목순 · 신청일순 · 기간순 · 지원자순 정렬
  * 승인 대기 · 모집 진행중 상태의 클래스만 필터링
  * 기간 내 승인 · 미승인 · 대기 상태 변경
  * Spring Data JPA Page 기반 페이징 처리

<br/>

### 후원

* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**포인트 후원**
  * 사용자 보유 포인트를 이용한 레시피 후원 기능
  * 후원 시 포인트 차감 및 레시피 작성자의 누적 수익 반영
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**포인트 충전**
  * PortOne API 연동을 통한 실거래 기반 포인트 충전 기능 구현
  * 실제 원화 결제 → 충전 포인트 적립 처리
  * 결제 요청·결제 검증·결제 성공/실패 응답 처리
  * PortOne 고유 결제 번호(Payment UID) 기반 중복 결제 방지
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 수익**
  * 사용자가 받은 후원 내역 기반 수익 조회
  * 수익 정산 가능 금액 표시
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 출금 내역**
  * 출금 요청/완료 내역 리스트 조회
  * 요청일 · 출금 금액 · 처리 상태(대기/완료) 표시
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 출금 계좌 관리**
  * 사용자 출금 계좌 등록/수정/삭제 기능
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 인출 관리**

<br/>

### 나의 냉장고

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**나의 냉장고 조회**
  * 재료명 · 이미지 · 양 · 카테고리 · 보관 장소 · 유통기한을 포함한 냉장고 재료 목록 표시
  * 양 · 카테고리를 포함한 냉장고 속 재료 수정
  * 냉장고 속 재료 삭제
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**재료 관리**
  * 재료명 · 이미지 · 카테고리 · 보관 장소 포함한 재료 등록
  * 등록한 재료 목록 조회
  * 재료명 기반 키워드 검색
  * 재료 즐겨찾기
  * 등록한 재료 삭제
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**나의 냉장고 채우기**
  * 미리 등록된 재료 중 양 · 유통기한을 작성하여 나의 냉장고에 등록
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**냉장고 파먹기**
  * 냉장고 재료와 레시피 재료 일치율이 70% 이상인 레시피 추천
  * 재료 일치율이 90% 이상인 경우 일치율 표시
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**장보기 메모**
  * 레시피 상세 메모에 재료 담기 기능 연동
  * 보기 완료 시 냉장고 기능과 연동해 식재료 등록 
  * 사용자가 메모에서 직접 구매할 식재료 추가/수정/삭제 가능
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**근처 마트 지도**
  * 카카오 Map API 기반 사용자 위치 중심 지도 표시 기능 구현
  * 사용자 주변 마트 지도·리스트 표시 

<br/>

### 댓글 · 리뷰

* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**댓글 목록**
  * 작성자 닉네임 · 작성자 이미지 · 작성일 · 내용 · 좋아요수 · 총 개수를 포함한 댓글과 대댓글 목록 표시
  * 최신순 · 오래된순 · 인기순 정렬
  * Spring Data JPA Page 기반 더보기 처리
  * 좋아요 및 신고
  * 기존 데이터를 기반으로 내용을 포함한 댓글 · 대댓글 수정
  * 댓글 · 대댓글 삭제
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**댓글 작성**
  * 내용을 포함한 댓글 작성
  * 로그인 여부에 따라 다르게 작성폼 상태 변경
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 작성한 댓글 관리**
  * 게시판 · 제목 · 작성자 닉네임 · 작성자 이미지 · 작성일 · 내용 · 총 개수를 포함한 댓글 목록 표시
  * Spring Data JPA Page 기반 더보기 처리
  * 기존 데이터를 기반으로 내용을 포함한 댓글 수정
  * 댓글 삭제
* <img src="https://img.shields.io/badge/하림-E0ECFE?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 댓글 관리**
  * 번호 · 게시판명 · 내용 · 작성자 · 작성일 · 좋아요수 · 신고수를 포함한 댓글 목록 표시
  * 제목 기반 키워드 검색
  * 게시판별 댓글 목록 조회
  * 번호순 · 내용순 · 작성일순 · 좋아요순 · 신고순 정렬
  * 신고수 클릭 시 해당 댓글의 신고 사유 · 신고자 목록 표시
  * 내용이 긴 경우 말줄임 처리하고 클릭 시 전체 내용 표시
  * Spring Data JPA Page 기반 페이징 처리
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**리뷰 목록**
  * 기존 데이터를 기반으로 별점 · 내용을 포함한 리뷰 수정
  * 리뷰 삭제
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**리뷰 작성**
  * 별점 및 내용을 포함한 리뷰 작성
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**마이페이지 작성한 리뷰 관리**
  * 내가 작성한 전체 리뷰 목록 조회
  * 레시피명 / 내가 남긴 별점 / 내용 / 작성일 등 리뷰정보 표시
  * 수정 / 삭제 가능
* <img src="https://img.shields.io/badge/다영-FDF0E1?style=flat-square" align="center">&nbsp;&nbsp;&nbsp;**관리자 리뷰 관리**
  * 전체 리뷰 목록을 테이블 형태로 조회
  * 작성일, 별점, 좋아요 수, 신고 수 정보로 필터링
  * 부적절한 리뷰 수정 및 삭제 기능


