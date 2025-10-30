### Home

* Project Overview
* 주요 기능이나 뷰 

<br/>

### Project Design
- System Architecture
- Database Design
- REST API Design  
  \-&nbsp;&nbsp;[REST API 공통 응답 구조 및 예외 처리 설계 v1](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdesign%5D-REST-API-%EA%B3%B5%ED%86%B5-%EC%9D%91%EB%8B%B5-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%EC%84%A4%EA%B3%84-v1)  
  \-&nbsp;&nbsp;[REST API 공통 응답 구조 및 예외 처리 설계 v2](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdesign%5D-REST-API-%EA%B3%B5%ED%86%B5-%EC%9D%91%EB%8B%B5-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%EC%84%A4%EA%B3%84-v2)
- Flow Chart
- db, 요구사항, 테이블 정의서, 기술 스택, 플로우차트
- API Document

<br/>

### Convention

* [Git Flow Branch](https://github.com/yum-recipe-project/zipmin/wiki/%5BConvention%5D-Git-Flow-Branch)
* Commit Convention
* Code Convention
* [Error Code Convention](https://github.com/yum-recipe-project/zipmin/wiki/%5BConvention%5D-Error-Code-Convention)
* Directory Structure

<br/>

### Feature Implementation

* 로그인  
  \-&nbsp;&nbsp;[Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (1) 환경구성](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1)
  \-&nbsp;&nbsp;[Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (2) 회원가입](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
  \-&nbsp;&nbsp;[Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (3) 일반로그인](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(3)-%EC%9D%BC%EB%B0%98%EB%A1%9C%EA%B7%B8%EC%9D%B8)
  \-&nbsp;&nbsp;[Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (4) 소셜로그인](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(4)-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8)
  \-&nbsp;&nbsp;[Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (5) 토큰재발급](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(5)-%ED%86%A0%ED%81%B0%EC%9E%AC%EB%B0%9C%EA%B8%89)
  \-&nbsp;&nbsp;[Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (6) 로그아웃](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(6)-%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83)
  \-&nbsp;&nbsp;[https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(7)-%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%A1%9C%EA%B7%B8%EC%9D%B8](Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (7) 관리자 로그인)

<br/>

### Deployment Guide

* [AWS 가입 및 인스턴스 생성하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-1.-AWS-%EA%B0%80%EC%9E%85-%EB%B0%8F-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)  
* [Amazon Linux 2 공식 AMI 선택하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-Amazon-Linux-2-%EA%B3%B5%EC%8B%9D-AMI-%EC%84%A0%ED%83%9D%ED%95%98%EA%B8%B0)  
* [MacOS에서 Termius와 FileZilla 사용하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-2.-MacOS%EC%97%90%EC%84%9C-Termius%EC%99%80-FileZilla-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)  
* [AWS에 OpenJDK 설치하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-3.-AWS%EC%97%90-OpenJDK-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)  
* [MacOS에서 AWS에 Tomcat 설치하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-4.-MacOS%EC%97%90%EC%84%9C-AWS%EC%97%90-Tomcat-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)  
* [AWS에 Oracle 18c 설치하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-5.-AWS%EC%97%90-Oracle-18c-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)  
* [JDBC 설정하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-6.-JDBC-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)  
* [MacOS에서 AWS에 JSP 프로젝트 배포하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-7.-MacOS%EC%97%90%EC%84%9C-AWS%EC%97%90-JSP-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)

<br/>

### Issues

* [@RequestBody DTO 값이 null로 들어오는 문제](https://github.com/yum-recipe-project/zipmin/wiki/%5BIssue%5D-@RequestBody-DTO-%EA%B0%92%EC%9D%B4-null%EB%A1%9C-%EB%93%A4%EC%96%B4%EC%98%A4%EB%8A%94-%EB%AC%B8%EC%A0%9C)
* [JPA에서 댓글을 좋아요 순으로 정렬하기 (@Fomula)](https://github.com/yum-recipe-project/zipmin/wiki/%5BIssue%5D-JPA%EC%97%90%EC%84%9C-%EB%8C%93%EA%B8%80%EC%9D%84-%EC%A2%8B%EC%95%84%EC%9A%94-%EC%88%9C%EC%9C%BC%EB%A1%9C-%EC%A0%95%EB%A0%AC%ED%95%98%EA%B8%B0-(@Fomula))
* [MapStruct Invalid bound statement](https://github.com/yum-recipe-project/zipmin/wiki/%5BIssue%5D-MapStruct-Invalid-bound-statement)
* [Mapstruct UnsatisfiedDependencyException caused by MapperImpl](https://github.com/yum-recipe-project/zipmin/wiki/%5BIssue%5D-Mapstruct-UnsatisfiedDependencyException-caused-by-MapperImpl)
* [Spring Security localhost에서 리디렉션한 횟수가 너무 많습니다](https://github.com/yum-recipe-project/zipmin/wiki/%5BIssue%5D-Spring-Security-localhost%EC%97%90%EC%84%9C-%EB%A6%AC%EB%94%94%EB%A0%89%EC%85%98%ED%95%9C-%ED%9A%9F%EC%88%98%EA%B0%80-%EB%84%88%EB%AC%B4-%EB%A7%8E%EC%8A%B5%EB%8B%88%EB%8B%A4)
* [Spring Security 적용 후 정적 리소스가 다운로드되는 문제](https://github.com/yum-recipe-project/zipmin/wiki/%5BIssue%5D-Spring-Security-%EC%A0%81%EC%9A%A9-%ED%9B%84-%EC%A0%95%EC%A0%81-%EB%A6%AC%EC%86%8C%EC%8A%A4%EA%B0%80-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C%EB%90%98%EB%8A%94-%EB%AC%B8%EC%A0%9C)
* [[deploy]net::ERR_CONNECTION_REFUSED](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D%5Bissue%5D-net::ERR_CONNECTION_REFUSED)
* [[deploy] Could not resolve placeholder 'JWT_SECRET' ‐ 환경 변수 누락](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D%5Bissue%5D-Could-not-resolve-placeholder-'JWT_SECRET'-%E2%80%90-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EB%88%84%EB%9D%BD)
* [[deploy] ORA‐00933: SQL command not properly ended](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D%5Bissue%5D-ORA%E2%80%9000933:-SQL-command-not-properly-ended)

<br/>

### Appendix

* References
* Version History
* Retrospective
