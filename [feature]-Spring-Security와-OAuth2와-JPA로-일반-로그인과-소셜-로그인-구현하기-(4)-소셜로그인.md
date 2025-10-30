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

### 동작 흐름

![image](https://github.com/user-attachments/assets/685ca9dd-45c4-4750-a340-9b3dcf0f26be)

<br/><br/>

### OAuth2Response

소셜 로그인 요청 시 네이버와 구글의 데이터 형식이 다르다. 이를 각각 받기 위해 인터페이스를 생성하고 이를 구현하도록 만든다.

```java
package com.project.zipmin.oauth2;

public interface OAuth2Response {
	
    // 제공자
    String getProvider();

    // 제공자에서 발급해준 ID
    String getProviderId();
	
    // 이메일
    String getEmail();
	
    // 사용자 이름
    String getName();
}
```

```java
package com.project.zipmin.oauth2;

import java.util.Map;

public class NaverResponse implements OAuth2Response {
    private final Map<String, Object> attribute;
	
    public NaverResponse(Map<String, Object> attribute) {
	this.attribute = (Map<String, Object>) attribute.get("response");
    }
	
    @Override
    public String getProvider() {
	return "naver";
    }
	
    @Override
    public String getProviderId() {
	return attribute.get("id").toString();
    }
	
    @Override
    public String getEmail() {
	return attribute.get("email").toString();
    }
	
    @Override
    public String getName() {
	return attribute.get("name").toString();
    }
}
```

```java
package com.project.zipmin.oauth2;

import java.util.Map;

public class GoogleResponse implements OAuth2Response {
	
    private final Map<String, Object> attribute;

    public GoogleResponse(Map<String, Object> attribute) {
	this.attribute = attribute;
    }
	
    @Override
    public String getProvider() {
	return "google";
    }
	
    @Override
    public String getProviderId() {
	return attribute.get("sub").toString();
    }
	
    @Override
    public String getEmail() {
	return attribute.get("email").toString();
    }
	
    @Override
    public String getName() {
	return attribute.get("name").toString();
    }
}
```

<br/><br/>

### CustomOAuth2User

```java
package com.project.zipmin.oauth2;

import java.util.ArrayList;
import java.util.Collection;
import java.util.Map;

import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.oauth2.core.user.OAuth2User;

import com.project.zipmin.dto.UserDto;

import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class CustomOAuth2User implements OAuth2User {
	
    private final UserDto userDto;
	
    @Override
    public Map<String, Object> getAttributes() {
	return null;
    }
	
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
	Collection<GrantedAuthority> collection = new ArrayList<>();
	collection.add(new GrantedAuthority() {
	    @Override
	    public String getAuthority() {
		return userDto.getRole();
	    }
	});
	return collection;
    }
	
    public int getId() {
	return userDto.getId();
    }
	
    @Override
    public String getName() {
	return userDto.getName();
    }
	
    public String getUsername() {
	return userDto.getUsername();
    }
	
    public String getNickname() {
	return userDto.getNickname();
    }
	
    public String getEmail() {
	return userDto.getEmail();
    }
}
```

<br/><br/>

### CustomOAuth2UserService

OAuth 2.0 인증을 통해 사용자 정보를 가져오는 역할 담당한다.<br/>
로그인한 적이 없다면 새로운 User를 생성하여 CustomOAuth2User를 반환한다.

```java
package com.project.zipmin.service;

import org.springframework.security.oauth2.client.userinfo.DefaultOAuth2UserService;
import org.springframework.security.oauth2.client.userinfo.OAuth2UserRequest;
import org.springframework.security.oauth2.core.OAuth2AuthenticationException;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.stereotype.Service;

import com.project.zipmin.dto.UserDto;
import com.project.zipmin.entity.User;
import com.project.zipmin.entity.Role;
import com.project.zipmin.oauth2.CustomOAuth2User;
import com.project.zipmin.oauth2.GoogleResponse;
import com.project.zipmin.oauth2.NaverResponse;
import com.project.zipmin.oauth2.OAuth2Response;
import com.project.zipmin.repository.UserRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class CustomOAuth2UserService extends DefaultOAuth2UserService {
	
    private final UserRepository userRepository;
	
    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {		

	// 1. 유저 정보(attributes) 가져오기
	OAuth2User oAuth2User = super.loadUser(userRequest);
		
	// 2. resistrationId 가져오기
	String registrationId = userRequest.getClientRegistration().getRegistrationId();
		
	// 3. 유저 정보 dto 생성
	OAuth2Response oAuth2Response = switch (registrationId) {
	    case "naver" -> new NaverResponse(oAuth2User.getAttributes());
	    case "google" -> new GoogleResponse(oAuth2User.getAttributes());
	     default -> null;
	};
		
	// 리소스 서버에서 발급 받은 정보로 사용자를 특정할 아이디값을 저장
	String username = oAuth2Response.getEmail();
		
	// 넘어온 회원정보가 이미 테이블에 존재하는지 확인
	User existData = userRepository.findByUsername(username);
		
	// 존재하지 않는다면 회원정보를 저장하고 CustomOAuth2User 반환
	if (existData == null) {
	    User user = User.createUser(username, oAuth2Response.getName(), oAuth2Response.getName(), oAuth2Response.getEmail(), Role.ROLE_USER, oAuth2Response.getProvider(), oAuth2Response.getProviderId());

	    user = userRepository.save(user);
			
	    UserDto userDto = new UserDto();
	    userDto.setId(user.getId());
	    userDto.setUsername(username);
	    userDto.setName(oAuth2Response.getName());
	    userDto.setNickname(oAuth2Response.getName());
	    userDto.setEmail(oAuth2Response.getEmail());
	    userDto.setRole("ROLE_USER");
			
	    return new CustomOAuth2User(userDto);
	}
	// 회원정보가 존재한다면 조회된 데이터로 반환
	else {
	    existData.updateUser(oAuth2Response.getEmail(), oAuth2Response.getName());
			
	    UserDto userDto = new UserDto();
	    userDto.setId(existData.getId());
	    userDto.setUsername(username);
	    userDto.setName(existData.getName());
	    userDto.setNickname(existData.getNickname());
	    userDto.setEmail(existData.getEmail());
	    userDto.setRole("ROLE_USER");
			
	    return new CustomOAuth2User(userDto);
	}
    }
	
}
```

<br/><br/>

### CustomOAuth2SuccessHandler

OAuth2 로그인 성공시 Handler이다.<br/>
AccessToken과 Refresh Token을 생성하고 쿠키에 담아 전달하고 Refresh Token은 DB에 저장한다.<br/>
소셜 로그인에 성공하면 클라이언트 측으로 redirect 한다. 이때 /oauth2-jwt-header 주소로 redirect 하는데 이에 대한 설명은 아래에서 설명하겠다.

```java
package com.project.zipmin.handler;

import java.io.IOException;
import java.net.URLEncoder;
import java.util.Collection;

import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.web.authentication.SimpleUrlAuthenticationSuccessHandler;
import org.springframework.stereotype.Component;

import com.project.zipmin.oauth2.CustomOAuth2User;
import com.project.zipmin.service.ReissueService;
import com.project.zipmin.util.CookieUtil;
import com.project.zipmin.util.JwtUtil;

import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

@Component
@RequiredArgsConstructor
public class CustomOAuthSuccessHandler extends SimpleUrlAuthenticationSuccessHandler {
	
    private final ReissueService reissureService;
    private final JwtUtil jwtUtil;
	
    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws IOException, ServletException {
		
	// OAuth2 로그인한 사용자 정보 추출
	CustomOAuth2User customOAuth2User = (CustomOAuth2User) authentication.getPrincipal();
	int id = customOAuth2User.getId();
	String username = customOAuth2User.getUsername();
	String name = customOAuth2User.getName();
	String nickname = customOAuth2User.getNickname();
		
	// 권한 정보 추출
	Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
	String role = authorities.iterator().next().getAuthority();
		
	// JWT 토큰 생성
	String access = jwtUtil.createJwt("access", id, username, nickname, role, 60 * 60 * 60L);
	String refresh = jwtUtil.createJwt("refresh", id, username, nickname, role, 86400_000L);
		
	// refresh 토큰 저장 (DB or Redis)
	reissureService.addRefresh(username, refresh, 86400_000L);
		
	// 쿠키에 토큰 저장
	response.addCookie(CookieUtil.createCookie("Authorization", access, 600));
	response.addCookie(CookieUtil.createCookie("refresh", refresh, 600));
		
	// 이름 인코딩 후 리다이렉트
	String encodeName = URLEncoder.encode(name, "UTF-8");
	response.sendRedirect("http://localhost:8586/oauth2-jwt-header?name=" + encodeName);
    }
}
```

<br/><br/>

### OAuth2Controller

CustomOAuth2SuccessHandler 클래스에서 AccessToken과 Refresh Token을 쿠키로 전달했다. 쿠키로 전달된 AccessToken은 CSRF 공격의 위험성이 존재하기 때문에 쿠키에 계속 보관할 수 없다. 따라서 로컬 스토리지에 보관해야하는데 자바스크립트에서 httpOnly 쿠키에 접근할 수 없기 때문에 프론트엔드에서 백엔드로 다시 요청하여 백엔드는 httpOnly 쿠키의 값을 헤더에 넣어 전송하고 프론트엔드는 응답받은 헤더의 액세스 토큰을 로컬 스토리지에 저장한다.<br/>
이와 관련된 코드가 바로 /oauth2-jwt-header에 대한 요청이다.

```java
package com.project.zipmin.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.service.OAuth2Service;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

@RestController
@RequiredArgsConstructor
public class OAuth2Controller {
    private final OAuth2Service oAuth2Service;
	
    @PostMapping("/oauth2-jwt-header")
    public ResponseEntity<ApiResponse> oAuth2JwtHeader(HttpServletRequest request, HttpServletResponse response) {
	return oAuth2Service.oauth2JwtHeaderSet(request, response);
    }
}
```

<br/><br/>

### OAuth2Service

소셜 로그인 후 쿠키에 담긴 액세스 토큰을 응답 헤더로 옮기는 메서드이다.<br/>
이제 프론트엔드 JS에서 Header에 접근할 수 있게 된다.<br/>
프론트엔드에서는 Header로 받은 액세스 토큰을 로컬 스토리지에 저장한다.

```java
package com.project.zipmin.service;

import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;

import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.AuthErrorCode;
import com.project.zipmin.api.AuthSuccessCode;
import com.project.zipmin.util.CookieUtil;

import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@Service
public class OAuth2Service {
	
    public ResponseEntity<ApiResponse> oauth2JwtHeaderSet(HttpServletRequest request, HttpServletResponse response) {
	Cookie[] cookies = request.getCookies();
	String access = null;
		
	// 쿠키가 존재하지 않으면 예외 발생
	if (cookies == null) {
	    throw new ApiException(AuthErrorCode.AUTH_COOKIE_MISSING);
	}
		
	// 쿠키에서 Authorization(access token) 추출
	for (Cookie cookie : cookies) {
		if (cookie.getName().equals("Authorization")) {
		    access = cookie.getValue();
	    }
	}
		
	// access token이 없으면 예외 발생
	if (access == null) {
	    throw new ApiException(AuthErrorCode.AUTH_TOKEN_MISSING);
	}
		
	// 기존 쿠키 삭제 (maxAge 0)
	response.addCookie(CookieUtil.createCookie("Authorization", null, 0));
	// access token을 응답 헤더에 추가 (Bearer 포맷)
	response.addHeader("Authorization", "Bearer " + access);
	// 상태 코드 200 설정 및 응답
	response.setStatus(HttpServletResponse.SC_OK);
		
	return ResponseEntity.status(AuthSuccessCode.AUTH_VALID_TOKEN.getStatus())
			.body(ApiResponse.success(AuthSuccessCode.AUTH_VALID_TOKEN, null));
    }
}
```

<br/><br/>

```java
package com.study.security.config;

@EnableWebSecurity
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {

    private final AuthenticationConfiguration authenticationConfiguration;
    private final ObjectMapper objectMapper;
    private final JwtUtil jwtUtil;
    private final CustomOAuth2UserService customOAuth2UserService;
    private final CustomOAuth2SuccessHandler customOAuth2SuccessHandler;
    private final ReissueService reissueService;
    private final UserRepository userRepository;

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration configuration) throws Exception {
        return configuration.getAuthenticationManager();
    }

    @Bean
    public BCryptPasswordEncoder bCryptPasswordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                .csrf(auth -> auth.disable())
                .formLogin(auth -> auth.disable())
                .httpBasic(auth -> auth.disable());

        http
                .oauth2Login(oauth2 -> oauth2
                        .userInfoEndpoint(userInfoEndpointConfig -> userInfoEndpointConfig
                                .userService(customOAuth2UserService))
                        .successHandler(customOAuth2SuccessHandler)
                );

        http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/", "/join", "/login",
                                "/oauth2-jwt-header", "/reissue").permitAll()
                        .anyRequest().authenticated());

        http
                .addFilterBefore(new JwtFilter(jwtUtil), UsernamePasswordAuthenticationFilter.class);

        http.exceptionHandling((exception) ->
                exception
                        .authenticationEntryPoint((request, response, authException) -> {
                            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                            response.setContentType("application/json");
                            response.setCharacterEncoding("utf-8");
                            ErrorMessage errorMessage = ErrorMessage.create(ErrorCode.ACCESS_DENIED_EXCEPTION.getCode(), "인증되지 않은 사용자입니다.");
                            response.getWriter().write(objectMapper.writeValueAsString(ApiResponse.fail(errorMessage)));
                        }));

        http
                .addFilterAt(new CustomLoginFilter(authenticationManager(authenticationConfiguration), jwtUtil, objectMapper, reissueService),
                        UsernamePasswordAuthenticationFilter.class);

        http
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS));

        http
                .cors(corsCustomizer -> corsCustomizer.configurationSource(request -> {
                    CorsConfiguration configuration = new CorsConfiguration();

                    configuration.setAllowedOrigins(Collections.singletonList("http://localhost:3000"));
                    configuration.setAllowedMethods(Collections.singletonList("*"));
                    configuration.setAllowCredentials(true);
                    configuration.setAllowedHeaders(Collections.singletonList("*"));
                    configuration.setMaxAge(3600L);
                    configuration.setExposedHeaders(Collections.singletonList("Authorization"));

                    return configuration;
                }));

        return http.build();
    }
}
```
