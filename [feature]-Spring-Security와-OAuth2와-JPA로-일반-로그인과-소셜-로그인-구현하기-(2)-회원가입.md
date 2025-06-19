### 개요

Spring Security 6.2.2 버전와 JWT 0.12.3을 사용해서 REST API 형식으로 응답하는 일반 로그인과 소셜 로그인을 구현했다.<br/>
이 글에서는 구현 방법을 다시 정리하며 이해를 돕고자 한다.<br/>
이 글을 확인하기 전에 <a href="" target="_blank">[feature] Spring Security와 OAuth2와 JPA로 일반 로그인과 소셜 로그인 구현하기 (1) 환경구성</a>를 먼저 참고하자.

<br/><br/>

### SecurityConfig

```java
package com.study.security.config;

@EnableWebSecurity
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {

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
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/", "/join", "/login").permitAll()
                        .anyRequest().authenticated());

        http
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS));

        return http.build();
    }
}
```

<br/><br/>

### UserJoinRequestDto

```java
package com.project.zipmin.dto;

import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;

import lombok.Data;

@Data
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class UserJoinRequestDto {
    private String username;
    private String password;
    private String name;
    private String nickname;
    private String tel;
    private String email;
}
```

<br/><br/>

### UserServiceImpl

회원가입 시 existsByUsername(String username)을 통해 이미 존재하는 사용자 아이디라면 에러를 발생시킨다.<br/>
처음 회원가입하는 사용자 아이디라면 패스워드를 암호화하여 DB에 저장한다.

```java
package com.study.security.service;

@Service
@Transactional
@RequiredArgsConstructor
public class UserService {

    private final UserMapper userMapper;
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @Override
    public UserResponseDto joinUser(UserJoinRequestDto userJoinDto) {
		
        User user = userMapper.toEntity(userJoinDto);
        user.setPassword(passwordEncoder.encode(userJoinDto.getPassword()));
        user.setRole(Role.ROLE_USER);
		
        Boolean exists = userRepository.existsByUsername(userJoinDto.getUsername());
        if (exists) {
            throw new ApiException(UserErrorCode.USER_USERNAME_DUPLICATED);
        }
        user = userRepository.save(user);
		
        return userMapper.toResponseDto(user);
        }
    }
}
```

<br/><br/>

### UserController

```java
package com.study.security.controller;

@RestController
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    // 사용자 생성 (회원가입)
    @PostMapping("/users")
    public ResponseEntity<?> addUser(@RequestBody UserJoinRequestDto userJoinRequestDto) {
		
        UserResponseDto userResponseDto  = userService.joinUser(userJoinRequestDto);

        return ResponseEntity.status(UserSuccessCode.USER_SIGNUP_SUCCESS.getStatus())
                    .body(ApiResponse.success(UserSuccessCode.USER_SIGNUP_SUCCESS, userResponseDto));
        }
    }

}
```