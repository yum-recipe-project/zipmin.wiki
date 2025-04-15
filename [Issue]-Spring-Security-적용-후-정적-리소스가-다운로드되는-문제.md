### 문제 상황

Spring Security를 적용한 후 로그인 시 브라우저에서 랜덤한 폰트 파일이 다운로드되는 기묘한 현상이 발생했다.<br/>
콘솔이나 네트워크 탭을 확인해보면 폰트 정적 리소스 요청이 정상적으로 처리되지 않고, 브라우저가 이를 파일 다운로드로 처리하고 있었다.<br/>
이는 보통 정적 리소스가 인증/인가 설정에 막혀 접근이 차단되었을 때 발생하는 대표적인 현상이다.

<br/>

### 문제 해결

Spring Security는 기본적으로 모든 요펑에 대해 인증을 요구하기 때문에 정적 리소스 경로에 대해서는 명시적으로 예외를 설정해줘야 한다.

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/css/**", "/js/**", "/fonts/**", "/images/**").permitAll()
            .anyRequest().authenticated()
        )
        .formLogin(form -> form
            .loginPage("/login.do")
            .permitAll()
        );

    return http.build();
}
```

이렇게 설정하면 정적 리소스가 인증 없이 로드되므로 폰트 깨짐 및 다운로드 현상 없이 화면이 정상적으로 표시된다.