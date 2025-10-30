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

### CustomLogoutFilter

```java
package com.project.zipmin.filter;

import java.io.IOException;

import org.springframework.web.filter.GenericFilterBean;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.AuthErrorCode;
import com.project.zipmin.api.UserErrorCode;
import com.project.zipmin.api.UserSuccessCode;
import com.project.zipmin.controller.ReissueController;
import com.project.zipmin.dto.UserResponseDto;
import com.project.zipmin.repository.UserRepository;
import com.project.zipmin.service.ReissueService;
import com.project.zipmin.util.CookieUtil;
import com.project.zipmin.util.JwtUtil;

import io.jsonwebtoken.ExpiredJwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.ServletRequest;
import jakarta.servlet.ServletResponse;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class CustomLogoutFilter extends GenericFilterBean {
	
    private final JwtUtil jwtUtil;
    private final ReissueService reissueService;
    private final UserRepository userRepository;
    private final ObjectMapper objectMapper;
	
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        doFilter((HttpServletRequest)request, (HttpServletResponse)response, chain);
    }
	
    private void doFilter(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        String requestUri = request.getRequestURI();
        if (!requestUri.matches("^\\/logout$")) {
            filterChain.doFilter(request, response);
            return;
        }
		
        String requestMethod = request.getMethod();
        if (!requestMethod.equals("POST")) {
            filterChain.doFilter(request, response);
            return;
        }
		
        String refresh = null;
        Cookie[] cookies = request.getCookies();
        for (Cookie cookie : cookies) {
            if (cookie.getName().equals("refresh")) {
	        refresh = cookie.getValue();
	    }
        }
		
	// 리프레시 토큰이 없습니다.
	if (refresh == null) {
	    throw new ApiException(AuthErrorCode.AUTH_REFRESH_TOKEN_MISSING);
        }
		
	// 리프레시 토큰이 만료되었습니다.
	try {
	    jwtUtil.isExpired(refresh);
	}
	catch (ExpiredJwtException e) {
	    throw new ApiException(AuthErrorCode.AUTH_REFRESH_TOKEN_EXPIRED);
	}
		
	// 리프레시 토큰이 아닙니다.
	String category = jwtUtil.getCategory(refresh);
	if (!category.equals("refresh")) {
            throw new ApiException(AuthErrorCode.AUTH_REFRESH_TOKEN_INVALID);
	}
		
	// 사용자가 존재하지 않습니다.
	String username = jwtUtil.getUsername(refresh);
	Boolean isExist = userRepository.existsByUsername(username);
	if (!isExist) {
            throw new ApiException(UserErrorCode.USER_NOT_FOUND);
	}
		
	reissueService.addRefresh(username, null, 0L);
	Cookie cookie = CookieUtil.deleteCookie("refresh");
		
	response.addCookie(cookie);
	response.setStatus(HttpServletResponse.SC_OK);
        response.setContentType("application/json");
        response.setCharacterEncoding("utf-8");
        response.getWriter().write(objectMapper.writeValueAsString(ApiResponse.success(UserSuccessCode.USER_LOGOUT_SUCCESS, null)));
    }
	
}
```

<br/><br/>

### SecurityConfig

```java
package com.project.zipmin.config;

import java.util.Arrays;
import java.util.Collections;

import javax.sql.DataSource;

import org.springdoc.api.ErrorMessage;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jmx.support.ObjectNameManager;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.oauth2.client.OAuth2LoginConfigurer.UserInfoEndpointConfig;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.SavedRequestAwareAuthenticationSuccessHandler;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.security.web.authentication.logout.LogoutFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.AuthErrorCode;
import com.project.zipmin.api.ErrorCode;
import com.project.zipmin.filter.CustomLoginFilter;
import com.project.zipmin.filter.CustomLogoutFilter;
import com.project.zipmin.filter.JwtFilter;
import com.project.zipmin.handler.AuthFailureHandler;
import com.project.zipmin.handler.CustomOAuthSuccessHandler;
import com.project.zipmin.repository.UserRepository;
import com.project.zipmin.service.CustomOAuth2UserService;
import com.project.zipmin.service.ReissueService;
import com.project.zipmin.util.JwtUtil;

import jakarta.servlet.DispatcherType;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
	
    private final JwtUtil jwtUtil;
    private final CustomOAuthSuccessHandler customOAuthSuccessHandler;
    private final CustomOAuth2UserService customOAuth2UserService;
    private final AuthenticationConfiguration authenticationConfiguration;
    private final ObjectMapper objectMapper;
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
		
	// cors 설정
	http.cors(corsCustomizer -> corsCustomizer.configurationSource(new CorsConfigurationSource() {
	    @Override
            public CorsConfiguration getCorsConfiguration(HttpServletRequest request) {
		CorsConfiguration configuration = new CorsConfiguration();
				
		// 모든 출처에서 요청 허용 (http://localhost:3000와 깉이 주소로 허용 가능)
		configuration.setAllowedOrigins(Collections.singletonList("http://localhost:8586"));
		// HTTP 메소드 (GET, POST 등 모든 요청)의 요청을 허용
		// configuration.setAllowedMethods(Collections.singletonList("*"));
		configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
		// 인증 정보 (쿠키, 인증 토큰 등)의 전송을 허용
		configuration.setAllowCredentials(true);
		// 모든 HTTP 헤더의 요청을 허용
		configuration.setAllowedHeaders(Collections.singletonList("*"));
		// 최대 우효기간 설정
		configuration.setMaxAge(3600L);
		// 브라우저가 접근할 수 있도록 특정 응답 헤더를 노출
		// configuration.setExposedHeaders(Collections.singletonList("access"));
		configuration.setExposedHeaders(Arrays.asList("Authorization", "Set-Cookie"));
				
		return configuration;
	    }
	}));
		
	// csrf 비활성화
	http.csrf((crsf) -> crsf.disable());
		
	// Form 로그인 방식 비활성화
	http.formLogin((auth) -> auth.disable());
		
	// HTTP Basic 인증 방식 비활성화
	http.httpBasic((auth) -> auth.disable());
		
	// JWT Filter (JWT인증을 사용할 수 있도록 addfilterBefore를 통해 JWTFilter를 UsernamePasswordAuthenticationFilter 전에 실행하도록 위치 지정)
	http.addFilterBefore(new JwtFilter(jwtUtil), UsernamePasswordAuthenticationFilter.class);
		
	http.addFilterBefore(new CustomLogoutFilter(jwtUtil, reissueService, userRepository, objectMapper), LogoutFilter.class);
		
	http.exceptionHandling((exception) -> 
	exception
	        .authenticationEntryPoint((request, response, authException) -> {
		    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
		    response.setContentType("application/json");
		    response.setCharacterEncoding("utf-8");
                    response.getWriter().write(objectMapper.writeValueAsString(ApiResponse.error(AuthErrorCode.AUTH_TOKEN_INVALID)));
	        }
	    )
        );
		
	// 기본 로그인 필터인 UsernamePasswordAuthenticationFilter 자리에 커스텀 로그인 필터를 대체하거나 삽입
	http.addFilterAt(new CustomLoginFilter(authenticationManager(authenticationConfiguration), jwtUtil, objectMapper, reissueService), UsernamePasswordAuthenticationFilter.class);
		
	// oauth2
	http.oauth2Login(oauth2 -> oauth2
	        .userInfoEndpoint(UserInfoEndpointConfig -> UserInfoEndpointConfig.userService(customOAuth2UserService))
	        .successHandler(customOAuthSuccessHandler)
	);
		
	// 경로별 인가 작업
	http.authorizeHttpRequests((auth) -> auth
		.dispatcherTypeMatchers(DispatcherType.FORWARD).permitAll()
		.requestMatchers("/").permitAll()
		.requestMatchers("/", "/login", "/logout", "/oauth2-jwt-header", "/reissue").permitAll()
		.requestMatchers("/user/**").permitAll()
		.requestMatchers("/users/**").permitAll()
		.requestMatchers("/recipe/**").permitAll()
		.requestMatchers("/kitchen/**").permitAll()
				
		.requestMatchers("/chompessor/**").permitAll()
		.requestMatchers("/chomp/**").permitAll()
				
		.requestMatchers("/comments", "/comments/**").permitAll()
				
		.requestMatchers("/cooking/**").permitAll()
		.requestMatchers("/fridge/**").permitAll()
				
		.requestMatchers("/mypage.do").permitAll()
		.requestMatchers("/mypage/**").permitAll()
				
		.requestMatchers("/admin/**").permitAll()
		.requestMatchers("/megazines/**").permitAll()
		.requestMatchers("/css/**", "/fonts/**", "/images/**", "/js/**", "/assets/**").permitAll()
		.anyRequest().authenticated()
	);
		
	// 세션 설정 (JWT 토큰 기반으로 움직이기 때문에 Session을 STATELESS 하도록 설정)
	http.sessionManagement((session) -> session
		.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
	);
		
	return http.build();
    }
}
```