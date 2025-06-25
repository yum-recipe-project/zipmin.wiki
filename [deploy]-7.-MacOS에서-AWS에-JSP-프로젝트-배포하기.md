## 1. 프로젝트 수정사항

### 1.1 CORS 설정 (SecurityConfig.java)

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

### 1.2 Axios 인스턴스 생성 (jwt.js)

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

만약 위의 내용을 수정하지 않으면 배포 후에 [[deploy][issue] net::ERR_CONNECTION_REFUSED](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D%5Bissue%5D-net::ERR_CONNECTION_REFUSED) 문제가 발생합니다.

<br/><br/><br/>

## 2. AWS와 Localhost의 버전

### 2.1 버전 확인

AWS에 JSP 프로젝트를 배포하기 위해서는 AWS WAS 환경과 Localhost WAS 환경이 일치해야 합니다.

1. AWS WAS 환경을 확인합니다.<br/>
집밥의민족 프로젝트의 경우 OpenJDK 17 / Tomcat 10.1 / Oracle 18c 입니다.
2. Localhost WAS 환경을 확인합니다.<br/>
집밥의민족 프로젝트의 경우 OpenJDK 21 / Tomcat 10.1 / Oracle 21c 입니다.

<br/>

### 2.2 프로젝트 다운그레이드

AWS에서는 JDK17로 설치되어 있으므로 프로젝트의 JDK 버전을 다운그레이드 해야 합니다. **프로젝트 > 우클릭 > Build Path > Configure Build Path ..** 를 클릭합니다.

우선 **Java Build Path**에서 버전을 변경해야 합니다. 기존의 JRE System Library를 지우고 **Add Library ..** 에서 다음 절차에 따라 새로운 라이브러리를 추가합니다.

![image](https://github.com/user-attachments/assets/62c8753d-8571-47bc-bef1-081cebed5c8c)

![image](https://github.com/user-attachments/assets/22944d66-9e74-4f50-bc47-94615a8a60aa)

![image](https://github.com/user-attachments/assets/08cc7b2b-a9cd-4756-a1a9-c95256414626)

![image](https://github.com/user-attachments/assets/55461d0d-6e0f-4730-891d-a06333781227)

![image](https://github.com/user-attachments/assets/78b90dac-41ec-4e9c-a0e3-858a89f454d5)

<br/><br/><br/>

## 3. JSP 프로젝트 파일 배포

### 3.1 배포용 war 파일 만들기

**프로젝트 > Export > WAR File** 을 눌러 배포용 war 파일을 만듭니다. 프로젝트명과 경로는 적절히 입력합니다.

![image](https://github.com/user-attachments/assets/73687630-8d63-4fc8-b3c4-7961d72a6929)

<br/>

### 3.2 AWS로 파일 전송

FileZilla 프로그램을 실행하여 서버에 접속하고 apache-tomcat-10.1.26/webapps/ 하위에 war 파일과 SQL 파일을 전송합니다.<br/>
Tomcat이 해당 .war 파일을 기본 웹 애플리케이션으로 인식하게 하려면, .war 파일의 이름을 ROOT.war로 변경한 후 업로드하면 됩니다.

![image](https://github.com/user-attachments/assets/161b4c10-a622-4a57-938e-e9fb4cd82784)

이후 Termius 프로그램을 실행하여 서버에 접속하고 다음 명령어로 Apache를 구동합니다.

```
cd apache-tomcat-10.1.42/bin
```

```
./startup.sh
```

<img src="https://github.com/user-attachments/assets/1c57714b-3226-4d4e-852f-355d246d6d3b" />

구동 후에는 war 파일이 압축 해제된 것을 확인할 수 있습니다.

<br/><br/><br/>

## 4. DB 계정 생성 및 데이터 임포트

### 4.1 DB 데이터 확인하기

다음 명령어로 webapps 하위의 폴더들을 확인하고 SQL 파일의 내용을 확인할 수 있습니다.

```
cd
```

```
cd apache-tomcat-10.1.26/webapps/
```

```
ls
```

```
cat Zipmin.sql
```

<img src="https://github.com/user-attachments/assets/31594bb3-df07-48c1-826f-40722576a4de" />

<br/><br/>

### 4.2 DB 실행

DB에 접속한 후 위에서 확인한 SQL 파일을 실행합니다.

```
sqlplus zipmin/패스워드
```

```
@Zipmin.sql
```

<img src="https://github.com/user-attachments/assets/a1dce14b-6159-4cc3-9751-5583d511f31d" />
