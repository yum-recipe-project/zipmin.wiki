### 개요

Spring Security 6.2.2 버전와 JWT 0.12.3을 사용해서 REST API 형식으로 응답하는 일반 로그인과 소셜 로그인을 구현했다.
이 글에서는 구현 방법을 다시 정리하며 이해를 돕고자 한다.

* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (1) 환경구성</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (2) 회원가입</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(3)-%EC%9D%BC%EB%B0%98%EB%A1%9C%EA%B7%B8%EC%9D%B8" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (3) 일반로그인</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(4)-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (4) 소셜로그인</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(5)-%ED%86%A0%ED%81%B0%EC%9E%AC%EB%B0%9C%EA%B8%89" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (5) 토큰재발급</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(6)-%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (6) 로그아웃</a>

<br/><br/>

