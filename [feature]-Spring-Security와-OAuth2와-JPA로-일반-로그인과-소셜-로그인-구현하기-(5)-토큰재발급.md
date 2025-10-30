### 개요

Spring Security 6.2.2 버전와 JWT 0.12.3을 사용해서 REST API 형식으로 응답하는 일반 로그인과 소셜 로그인을 구현했다.<br/>
이 글에서는 구현 방법을 다시 정리하며 이해를 돕고자 한다.<br/>

* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (1) 환경구성](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1)
* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (2) 회원가입](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (3) 일반로그인](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(3)-%EC%9D%BC%EB%B0%98%EB%A1%9C%EA%B7%B8%EC%9D%B8)
* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (4) 소셜로그인](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(4)-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8)
* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (5) 토큰재발급](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(5)-%ED%86%A0%ED%81%B0%EC%9E%AC%EB%B0%9C%EA%B8%89)
* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (6) 로그아웃](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(6)-%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83)
* [[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (7) 관리자 로그인](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-%287%29-%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%A1%9C%EA%B7%B8%EC%9D%B8)

<br/><br/>

### 동작 원리

![image](https://github.com/user-attachments/assets/a5449ccd-fb25-4d09-a7d3-bd1df863d596)

Access Token이 만료되었을 때 Refresh Token을 사용하여 재발급 받는다. 이때 보안성을 강화하기 위해 Refresh Rotate를 사용했다.<br/>
Refresh Rotate는 Reissue 엔드포인트에서 Refresh Token을 받아 Access Token 갱신 시 Refresh Token도 함께 갱신하는 방법이다.

<br/><br/>

### ReissueController

```java
package com.project.zipmin.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.AuthSuccessCode;
import com.project.zipmin.dto.TokenDto;
import com.project.zipmin.service.ReissueService;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

@RestController
@RequiredArgsConstructor
public class ReissueController {

    private final ReissueService reissueService;
	
    @PostMapping("/reissue")
    public ResponseEntity<?> reissue(HttpServletRequest request, HttpServletResponse response) {
	TokenDto token = reissueService.reissue(request, response);
		
	return ResponseEntity.status(AuthSuccessCode.AUTH_TOKEN_REISSUE_SUCCESS.getStatus())
		.body(ApiResponse.success(AuthSuccessCode.AUTH_TOKEN_REISSUE_SUCCESS, token));
    }
}
```

<br/><br/>

### ReissueService

ReissueService는 액세스 토큰의 재발급 요청을 처리한다.<br/>
쿠키에서 리프레시 토큰을 추출하고 유효성 검사 및 DB와의 리프레시 일치 여부를 확인한다.<br/>
검증되면 새로운 액세스 토큰과 리프레시 토큰을 발급하고 쿠키에 저장한다.

```java
package com.project.zipmin.service;

import java.sql.Date;

import org.springframework.stereotype.Service;

import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.AuthErrorCode;
import com.project.zipmin.dto.TokenDto;
import com.project.zipmin.entity.User;
import com.project.zipmin.repository.UserRepository;
import com.project.zipmin.util.CookieUtil;
import com.project.zipmin.util.JwtUtil;

import io.jsonwebtoken.ExpiredJwtException;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;

@Service
@Transactional
@RequiredArgsConstructor
public class ReissueService {
	
    private final UserRepository userRepository;
    private final JwtUtil jwtUtil;
	
    public TokenDto reissue(HttpServletRequest request, HttpServletResponse response) {
		
	String refresh = null;
	Cookie[] cookies = request.getCookies();
		
	// 쿠키에서 refresh token 추출
	for (Cookie cookie : cookies) {
	    if (cookie.getName().equals("refresh")) {
		refresh = cookie.getValue();
	    }
	}
		
	if (refresh == null) {
	    throw new ApiException(AuthErrorCode.AUTH_REFRESH_TOKEN_MISSING);
	}
		
	// 만료 여부 확인
	try {
	    jwtUtil.isExpired(refresh);
	}
	catch (ExpiredJwtException e) {
	    throw new ApiException(AuthErrorCode.AUTH_REFRESH_TOKEN_EXPIRED);
	}
		
	// 토큰 타입 확인
	String category = jwtUtil.getCategory(refresh);
	if (!category.equals("refresh")) {
	    throw new ApiException(AuthErrorCode.AUTH_REFRESH_TOKEN_EXPIRED);
	}
		
	// 사용자 정보 추출
	int id = jwtUtil.getId(refresh);
	String username = jwtUtil.getUsername(refresh);
	String nickname = jwtUtil.getNickname(refresh);
	String role = jwtUtil.getRole(refresh);
		
	// DB의 refresh token과 일치 여부 확인
	String refreshToken = userRepository.findByUsername(username).getRefresh();
	if (!refreshToken.equals(refresh)) {
	    throw new ApiException(AuthErrorCode.AUTH_TOKEN_INVALID);
	}
		
	// 새로운 토큰 생성
	String newAccess = jwtUtil.createJwt("access", id, username, nickname, role, 600_000L);
	String newRefresh = jwtUtil.createJwt("refresh", id, username,  nickname, role, 86400_000L);
		
	// DB에 새로운 refresh 저장
	addRefresh(username, newRefresh, 84600_000L);
		
	// 응답 쿠키 설정
	TokenDto tokenDto = TokenDto.toDto(newAccess);
	response.addCookie(CookieUtil.createCookie("refresh", newRefresh, 86_400));
		
	return tokenDto;
    }
	
    public void addRefresh(String username, String refresh, Long expiredMs) {
	Date date = new Date(System.currentTimeMillis() + expiredMs);
	User user = userRepository.findByUsername(username);
	user.updateRefresh(refresh, date.toString());
    }

}
```