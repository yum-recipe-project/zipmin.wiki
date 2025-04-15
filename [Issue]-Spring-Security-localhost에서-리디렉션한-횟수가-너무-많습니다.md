### 문제 상황

Spring Security 설정 과정에서 커스텀 로그인 페이지를 지정했는데 특정 페이지 접근 시 무한 리디렉션이 발생하는 문제가 있었다.

1. `/`는 메인 인덱스로 모든 유저가 접근할 수 있고, `/recipe/**`는 USER 권한을 가진 사용자만 접근할 수 있다.
2. `/recipe`에 접근할 경우 사용자가 로그인하지 않았거나 USER 권한이 없으면 `user/login.do` 으로 튕겨나가야 한다.

이때 로그인 하지 않은 사용자가 `/recipe`로 접근할 경우 `/user/login.do`로 가지 않고 localhost에서 리디렉션한 횟수가 너무 많다는 오류가 발생했다.

<br/>

### 문제 해결

결론부터 말하면 `/user/login.do` 페이지를 USER 권한을 가진 사용자만 접속할 수 있도록 허용하는 아이러니를 저질렀기 때문이다.<br/>
로그인을 해야하는데 로그인하려면 권한이 필요하고 권한이 필요한데 로그인 해야하고 로그인을 해야되는데 권한이 필요하고 권한이 필요한데 로그인 해야하고... 영원히 도는 while문처럼 무한 루프를 벗어나지 못해 페이지가 에러를 띄우는 것이다.

무한 루프를 탈출하기 위해 `/user/**` 혹은 `/user/login.do`를 인증되지 않은 사용자도 접근할 수 있도록 설정해준다.

```java
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
	http.csrf((crsf) -> crsf.disable())
		.cors((cors) -> cors.disable())
		.authorizeHttpRequests((request) -> request
			.dispatcherTypeMatchers(DispatcherType.FORWARD).permitAll()
			.requestMatchers("/").permitAll()
			.requestMatchers("/user/**").permitAll()
		);
		http.formLogin((formLogin) -> formLogin
			.loginPage("/user/login.do")
			.defaultSuccessUrl("/", false)
			.failureHandler(authFailureHandler) 
			.usernameParameter("id")
			.passwordParameter("password") 
			.permitAll());
		
		return http.build();
	}
}
```

황당한 실수지만 의외로 많이 겪을 것 같다.