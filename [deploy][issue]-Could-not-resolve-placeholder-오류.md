### 문제 상황

배포 후 애플리케이션에 접근하자 '**Origin 서버가 대상 리소스를 위한 현재의 representation을 찾지 못했거나, 그것이 존재하는지를 밝히려 하지 않습니다**' 라는 메시지가 나타났습니다.

애플리케이션이 정상 가동되지 않은 것으로 판단되어 로그를 확인해보았습니다.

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
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'jwtUtil' defined in file [/home/ec2-user/apache-tomcat-10.1.31/webapps/ROOT/WEB-INF/classes/com/project/zipmin/util/JwtUtil.class]: Unexpected exception during bean creation
```

즉, @Component, @Service, @Bean 등으로 등록된 JwtUtil 클래스 내부에서 예기치 못한 예외로 인해 Bean 생성에 실패했고, 이로 인해 애플리케이션 기동 자체가 실패한 상태였습니다.


<br/><br/>

### 원인 분석

에러를 더 자세히 확인한 결과 다음과 같은 메시지가 이어졌습니다.

```
Caused by: org.springframework.util.PlaceholderResolutionException:
Could not resolve placeholder 'JWT_SECRET' in value "${JWT_SECRET}"
```

환경 변수로 등록되어야 할 JWT_SECRET 값이 존재하지 않아 애플리케이션 부팅에 실패한 것입니다.

<br/><br/>

### 해결 방법

Tomcat 실행 환경에 환경변수를 등록해주었습니다.

```
vi .bash_profile
```

<img src="https://github.com/user-attachments/assets/58a00e52-c04c-42c5-9aff-71edd283e4de" />

```
source .bash_profile
```

환경 변수를 등록한 뒤 Tomcat을 재시작하여 애플리케이션을 정상적으로 기동시킬 수 있었습니다

```
cd apache-tomcat-10.1.31/bin
```

```
./shutdown.sh
```

```
./startup.sh
```

<br/><br/>

### 결과

정상적으로 애플리케이션이 기동되었습니다.