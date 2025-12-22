### 문제 상황

Jenkins를 통해 Docker 이미지를 빌드해 EC2 서버에 배포한 뒤 애플리케이션에 접근했지만 **모든 요청이 404로 응답하는 문제가 발생**했습니다. 컨테이너는 정상적으로 실행 중이었고 포트 바인딩에도 문제가 없었기 때문에 처음에는 컨트롤러 매핑이나 경로 설정 오류를 의심했습니다. 하지만 로컬 환경에서는 정상적으로 동작하고 있었고 설정 파일 역시 배포 환경과 큰 차이가 없었습니다.

이처럼 서버가 정상적으로 실행 중인데도 404만 반환되는 경우에는 Tomcat은 기동되었지만 Spring 애플리케이션이 제대로 로드되지 않았을 가능성을 의심해볼 필요가 있습니다. Tomcat 입장에서는 배포된 애플리케이션이 없는 상태로 인식되기 때문에 요청을 처리할 대상이 없어 모든 요청을 404로 응답하게 됩니다.

<br/><br/>

### 로그 분석

다음 명령어로 로그를 확인했습니다.

```
docker logs zipmin
```

로그 하단에서 다음과 같은 에러를 발견했습니다.

```
java.lang.UnsupportedClassVersionError: com/project/zipmin/ServletInitializer has been compiled by a more recent
version of the Java Runtime (class file version 65.0),
this version of the Java Runtime only recognizes class file versions up to 61.0
```

이는 클래스 파일 버전 불일치를 의미하며 곧 Java 버전 불일치를 의미합니다.

* class file version 65 → Java 21
* class file version 61 → Java 17

즉 애플리케이션은 Java 21로 빌드되었지만 Docker 컨테이너 내부에서는 Java 17로 실행되고 있었습니다.

<br/><br/>

### 원인 분석

프로젝트의 **build.gradle** 파일을 다시 확인해보니 Java 21을 기준으로 빌드하도록 설정되어 있었습니다.

```
java {
	toolchain {
		languageVersion = JavaLanguageVersion.of(21)
	}
}
```

반면 **Dockerfile**에서는 다음과 같은 Tomcat 이미지를 사용하고 있었습니다.

```
FROM tomcat:10.1-jdk17-temurin
```

이 지점에서 수동 배포와 자동 배포에 차이가 있습니다.

과거 수동 배포시에는 로컬 환경에 Java 21이더라도 배포 전에 Build Path를 Java 17로 맞춰 WAR 파일을 export 했기 때문에 **Java 17로 컴파일된 WAR**를 만들 수 있었습니다. 즉 빌드 단계에서 이미 실행 환경에 맞는 Java 버전으로 결과물을 생성했습니다.

하지만 Jenkins 기반 자동 배포에서는 WAR 파일이 Jenkins 빌드 단계에서 생성되며 이때 사용되는 Java 버전은 **build.gradle** 파일 설정을 따릅니다. Dockerfile에 명시한 jdk17은 빌드 버전을 바꾸는 역할이 아니라 **이미 만들어진 WAR를 실행할 런타임 환경**을 결정할 뿐이빈다.

결과적으로 Java 21로 컴파일된 WAR를 Java 17 JVM에서 실행하려다 클래스 로딩 단계에서 실패했고 Spring 애플리케이션 컨텍스트가 올라오지 않아 모든 요청이 404로 응답하게 되었습니다.

<br/><br/>

### 문제 해결

해결 방법은 빌드에 사용한 Java 버전과 Docker 실행 환경의 Java 버전을 일치시키는 것이었습니다. 여기서는 Docker 이미지의 JDK 버전을 상향하는 방식을 선택했습니다.

```
FROM tomcat:10.1-jdk21-temurin
```

이미지를 다시 빌드하고 컨테이너를 재실행한 뒤에는 기존에 404를 반환하던 모든 엔드포인트가 정상적으로 동작하는 것을 확인했습니다.

<br/><br/>

### 돌아보며

이번 이슈에서 가장 헷갈렸던 점은 에러가 아닌 404로 문제 증상이 나타났다는 점이었습니다. 보통 Java 버전 문제가 있으며 애플리케이션이 바로 기동 실패할 것이라고 생각했지만 WAR 배포와 외부 Tomcat 환경에서는 Tomcat은 정상적으로 떠 있으면서 Spring 애플리케이션만 로드되지 않는 상황이 충분히 발생할 수 있습니다.