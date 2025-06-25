### 문제 상황

배포 후 애플리케이션에 접속 시 프론트엔드에서 net::ERR_CONNECTION_REFUSED 오류가 발생했습니다.

<br/>

### CORS 설정 (SpringConfig.java)

```java
// cors 설정
http.cors(corsCustomizer -> corsCustomizer.configurationSource(new CorsConfigurationSource() {

    @Override
    public CorsConfiguration getCorsConfiguration(HttpServletRequest request) {
        CorsConfiguration configuration = new CorsConfiguration();
				
        // 모든 출처에서 요청 허용 (http://localhost:3000와 같이 주소로 허용 가능)
        configuration.setAllowedOrigins(List.of(
                "http://localhost:8586",
                "http://ec2-43-202-4-20.ap-northeast-2.compute.amazonaws.com:8586"
            )
        );

        ...

        return configuration;
    }
}));
```

<br/>

### Axios 인스턴스 설정 (jwt.js)

```js
/**
 * axios 인스턴스를 생성
 */
const baseURL = location.hostname === 'localhost'
  ? 'http://localhost:8586'
  : 'http://ec2-43-202-4-20.ap-northeast-2.compute.amazonaws.com:8586';

const instance = axios.create({
	baseURL: baseURL,
	withCredentials: true
});
```

<br/><br/>

### 결과

AWS EC2 배포 서버에서 /dummy API가 정상 응답했습니다.