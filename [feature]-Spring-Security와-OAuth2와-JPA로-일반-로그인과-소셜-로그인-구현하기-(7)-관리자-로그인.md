### 개요

Spring Security 6.2.2 버전와 JWT 0.12.3을 사용해서 REST API 형식으로 응답하는 일반 로그인과 소셜 로그인을 구현했다.
이 글에서는 구현 방법을 다시 정리하며 이해를 돕고자 한다.

* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (1) 환경구성</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (2) 회원가입</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(3)-%EC%9D%BC%EB%B0%98%EB%A1%9C%EA%B7%B8%EC%9D%B8" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (3) 일반로그인</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(4)-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (4) 소셜로그인</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(5)-%ED%86%A0%ED%81%B0%EC%9E%AC%EB%B0%9C%EA%B8%89" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (5) 토큰재발급</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(6)-%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (6) 로그아웃</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-%287%29-%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%A1%9C%EA%B7%B8%EC%9D%B8" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (7) 관리자 로그인</a>

<br/><br/>

### 요구사항

* `/login` → 일반 사용자 및 관리자 모두 로그인 가능
* `/admin/login` → ROLE_ADMIN 또는 ROLE_SUPER_ADMIN 권한이 있어야 로그인 가능
* 로그인 성공 시 JWT 발급
* 일반 사용자가 `/admin/login` 으로 로그인 시도 시 401 Unauthorized 반환



<br/><br/>

### CustomAdminLoginFilter

CustomLoginFilter.java 의 `successfulAuthentication()` 메서드에서 요청 URI와 사용자 권한(role)을 검사합니다.

```java
package com.project.zipmin.filter;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Collection;
import java.util.Iterator;

import org.springdoc.api.ErrorMessage;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.util.StreamUtils;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.AuthErrorCode;
import com.project.zipmin.api.AuthSuccessCode;
import com.project.zipmin.api.ErrorCode;
import com.project.zipmin.api.UserSuccessCode;
import com.project.zipmin.dto.CustomUserDetails;
import com.project.zipmin.dto.TokenDto;
import com.project.zipmin.service.ReissueService;
import com.project.zipmin.util.CookieUtil;
import com.project.zipmin.util.JwtUtil;

import jakarta.servlet.FilterChain;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.Data;
import lombok.RequiredArgsConstructor;

/**
 * 사용자 로그인 요청을 처리하는 커스텀 필터입니다.
 *
 * JSON 형식의 사용자 인증 정보를 처리하여,
 * 인증 성공 시 JWT 토큰을 발급하고
 * 인증 실패 시 401 응답을 반환합니다.
 * 
 * @author 정하림
 * @since 1.0 (2025-06-01)
 */
@RequiredArgsConstructor
public class CustomAdminLoginFilter extends UsernamePasswordAuthenticationFilter {

    ...
	
    @Override
    protected void successfulAuthentication(HttpServletRequest request, HttpServletResponse response, FilterChain chain, Authentication authentication) throws IOException {
        CustomUserDetails customUserDetails = (CustomUserDetails) authentication.getPrincipal();
		
        int id = customUserDetails.getId();
        String username = customUserDetails.getUsername();
        String nickname = customUserDetails.getNickname();
		
        Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
        Iterator<? extends GrantedAuthority> iterator = authorities.iterator();
        GrantedAuthority auth = iterator.next();
        String role = auth.getAuthority();
		
        // 관리자 로그인 요청일 경우 관리자 권한이 아니면 로그인 실패 처리
        if (request.getRequestURI().equals("/admin/login") && !role.equals("ROLE_SUPER_ADMIN") && !role.equals("ROLE_ADMIN")) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType("application/json");
            response.setCharacterEncoding("utf-8");
            response.getWriter().write(objectMapper.writeValueAsString(ApiResponse.error(AuthErrorCode.AUTH_UNAUTHORIZED)));
            return;
        }
		
        // JWT 토큰 발급 및 응답
        String access = jwtUtil.createJwt("access", id, username, nickname, role, 60 * 60 * 60L);
        String refresh = jwtUtil.createJwt("refresh", id, username, nickname, role, 86400_000L);
		
        // refresh 토큰 저장 (DB or Redis)
        reissueService.addRefresh(username, refresh, 86400_000L);
		
        TokenDto tokenDto = TokenDto.toDto(access);
        response.addCookie(CookieUtil.createCookie("refresh", refresh, 86_400));
        response.setContentType("application/json");
        response.setCharacterEncoding("utf-8");
        response.getWriter().write(objectMapper.writeValueAsString(ApiResponse.success(UserSuccessCode.USER_LOGIN_SUCCESS, tokenDto)));
    }

    ...
}

```

<br/><br/>

### SecurityConfig.java

SecurityConfig에 필터를 등록하고 /admin/login 요청이 Security Filter를 통과할 수 있도록 허용합니다.

```java
package com.project.zipmin.config;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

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
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.security.web.authentication.logout.LogoutFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.AuthErrorCode;
import com.project.zipmin.filter.CustomLoginFilter;
import com.project.zipmin.filter.CustomLogoutFilter;
import com.project.zipmin.filter.JwtFilter;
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
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

        // 기본 로그인용 필터
        CustomLoginFilter userLoginFilter = new CustomLoginFilter(authenticationManager(authenticationConfiguration), jwtUtil, objectMapper, reissueService);
        userLoginFilter.setFilterProcessesUrl("/login");

        // 관리자 로그인용 필터
        CustomAdminLoginFilter adminLoginFilter = new CustomAdminLoginFilter(authenticationManager(authenticationConfiguration), jwtUtil, objectMapper, reissueService);
        adminLoginFilter.setFilterProcessesUrl("/admin/login");

        http.addFilterAt(userLoginFilter, UsernamePasswordAuthenticationFilter.class);
        http.addFilterBefore(adminLoginFilter, UsernamePasswordAuthenticationFilter.class);
		
        ...

        // 경로별 인가 작업
        http.authorizeHttpRequests((auth) -> auth
                .dispatcherTypeMatchers(DispatcherType.FORWARD).permitAll()
                .requestMatchers("/").permitAll()
                .requestMatchers("/", "/login", "/admin/login", "/logout", "/oauth2-jwt-header", "/reissue").permitAll()
                .requestMatchers("/user/**").permitAll()
                .requestMatchers("/users/**").permitAll()
				
                .requestMatchers("/recipe/**").permitAll()
                .requestMatchers("/recipes", "/recipes/**").permitAll()
				
                .requestMatchers("/kitchen/**").permitAll()
                .requestMatchers("/guides/**").permitAll()
				
                .requestMatchers("/chompessor/**").permitAll()
                .requestMatchers("/chomp", "/chomp/**", "/votes", "/votes/**", "/megazines", "/megazines/**", "events", "/events/**").permitAll()
				
                .requestMatchers("/comments", "/comments/**").permitAll()
				
                .requestMatchers("/cooking/**").permitAll()
                .requestMatchers("/classes", "/classes/**").permitAll()
				
                .requestMatchers("/fridge/**").permitAll()
				
                .requestMatchers("/mypage.do").permitAll()
                .requestMatchers("/mypage/**").permitAll()
                
                .requestMatchers("/admin/login.do").permitAll()
                // .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/admin/**").permitAll()
                .requestMatchers("/css/**", "/fonts/**", "/images/**", "/js/**", "/assets/**", "/files/**").permitAll()
				
                // Swagger 관련 경로 모두 허용
                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**", "/swagger-resources/**", "/swagger-ui.html", "/webjars/**"
                ).permitAll()
				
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