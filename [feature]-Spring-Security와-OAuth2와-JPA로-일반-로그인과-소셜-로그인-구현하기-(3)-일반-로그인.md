### 개요

Spring Security 6.2.2 버전와 JWT 0.12.3을 사용해서 REST API 형식으로 응답하는 일반 로그인과 소셜 로그인을 구현했다.<br/>
이 글에서는 구현 방법을 다시 정리하며 이해를 돕고자 한다.<br/>

* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (1) 환경구성</a>
* <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-Spring-Security%EC%99%80-OAuth2%EC%99%80-JPA%EB%A1%9C-%EC%9D%BC%EB%B0%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EA%B3%BC-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (2) 회원가입</a>

<br/><br/>

### 동작 흐름

![image](https://github.com/user-attachments/assets/e9596dcd-63c0-4932-9914-4a2c4c12aa53)

* 로그인 (인증): 로그인 요청을 받은 후 JWT 토큰을 생성하여 응답한다.
  * UsernamePasswordAuthenticationFilter를 통해 회원을 검증하는 로직을 작성한다.
  * AuthenticationManager 내부에 아이디와 비밀번호를 넘겨 로그인 검증을 진행한다.
  * SuccessfulAuth 메서드를 통해서 로그인이 성공하면 JWT 토큰을 만들어 응답한다.
* 경로 접근 (인가): Jwt Filter를 통해 요청의 헤더에서 JWT를 찾아 검증을 하고 일시적 요청에 대한 Session을 생성한다. (생성된 세션은 요청이 끝나면 소멸됨)
  * JWT Token을 클라이언트가 보내면 JWT Filter에서 토큰을 검증한다.
  * 검증에 성공시 SecurityContextHolder Session에서 임의의 세션을 만든다.
  * 만들어진 세션은 인가 작업이 필요한 경로에 접근할 때 사용된다.

<br/><br/>

### CustomUserDetails

Spring Security에서 제공하는 UserDetails를 사용하여 사용자 인증을 진행할 수 있다.<br/>
프로젝트에서는 UserDetails를 커스텀해서 사용자 정보를 받아온다.

```java
package com.project.zipmin.dto;

import java.util.ArrayList;
import java.util.Collection;

import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import com.project.zipmin.entity.User;

import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class CustomUserDetails implements UserDetails {
	
    private final User user;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        Collection<GrantedAuthority> collection = new ArrayList<>();
        collection.add(new GrantedAuthority() {
			
            @Override
            public String getAuthority() {
                return user.getRole().name();
            }
        });
        return collection;
    }
	
    public int getId() {
        return user.getId();
    }
	
    @Override
    public String getUsername() {
        return user.getUsername();
    }
	
    @Override
    public String getPassword() {
        return user.getPassword();
    }
	
    public String getNickname() {
        return user.getNickname();
    }
	
    @Override
    public boolean isAccountNonExpired() {
        return UserDetails.super.isAccountNonExpired();
    }
	
    @Override
    public boolean isAccountNonLocked() {
        return UserDetails.super.isAccountNonLocked();
    }
	
    @Override
    public boolean isCredentialsNonExpired() {
        return UserDetails.super.isCredentialsNonExpired();
    }
	
    @Override
    public boolean isEnabled() {
        return UserDetails.super.isEnabled();
    }
	
}
```

<br/><br/>

### CustomUserDetailsService

마찬가지로 Spring Security에서 제공하는 UserDetailsService를 커스텀하여 작성했다.

```java
package com.project.zipmin.service;

import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.UserErrorCode;
import com.project.zipmin.dto.CustomUserDetails;
import com.project.zipmin.entity.User;
import com.project.zipmin.repository.UserRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {
	
    private final UserRepository userRepository;
	
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		
        User user = userRepository.findByUsername(username);
		
        if (user == null) {
            throw new ApiException(UserErrorCode.USER_NOT_FOUND);
        }
		
        return new CustomUserDetails(user);
    }
}
```











