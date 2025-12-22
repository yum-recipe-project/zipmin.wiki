### 문제 상황

배포 후 애플리케이션에 접속 시 프론트엔드에서 **net::ERR_CONNECTION_REFUSED** 오류가 발생했습니다.
<br/><br/>

### 로그 확인

```
cd
```

```
cd apache-tomcat-10.1.31/logs/
```

```
cat catalina.out
```

로그 하단에서 다음과 같은 에러를 발견했습니다.

```
Access to XMLHttpRequest at 'http://localhost:8586/dummy' from origin 'http://ec2-13-125-237-65.ap-northeast-2.compute.amazonaws.com:8586' has been blocked by CORS policy: Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

이 오류는 서버에서 CORS(Cross-Origin Resource Sharing) 설정을 하지 않아서 발생한 전형적인 CORS 문제입니다.

<br/>

### 해결 방법

SpringConfig.java 파일에서 CORS를 설정합니다.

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

jwt.js 파일에서 Axios 인스턴스를 설정합니다.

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