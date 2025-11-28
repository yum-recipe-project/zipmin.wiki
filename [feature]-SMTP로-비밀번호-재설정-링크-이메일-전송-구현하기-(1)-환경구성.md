### 잃어버린 비밀번호를 어떻게 찾지?

비밀번호를 찾는 방식은 여러 가지가 있지만 대표적으로 다음 세 가지가 많이 사용됩니다.

1. 임시 비밀번호를 발급해 일시적으로 로그인하도록 하는 방식
2. 비밀번호 재설정 링크를 생성해 이메일로 전달하는 방식
3. 이메일로 인증코드를 보내고 해당 코드가 일치하면 비밀번호를 재설정하는 방식

이 중에서 보안성과 사용자 경험을 고려해 **비밀번호 재설정 링크를 이메일로 보내는 방식**을 선택했습니다.

<br/><br/>

### 의존 설정 (build.gradle)

```java
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-security'
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-jdbc'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	compileOnly 'org.projectlombok:lombok'
	runtimeOnly 'com.oracle.database.jdbc:ojdbc11'
	annotationProcessor 'org.projectlombok:lombok'
	providedRuntime 'org.springframework.boot:spring-boot-starter-tomcat'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
	implementation 'org.springframework.security:spring-security-taglibs'

	// JSP
	implementation 'jakarta.servlet:jakarta.servlet-api'
	implementation 'jakarta.servlet.jsp.jstl:jakarta.servlet.jsp.jstl-api'
	implementation 'org.glassfish.web:jakarta.servlet.jsp.jstl'
	implementation 'org.apache.tomcat.embed:tomcat-embed-jasper'
	
	// 자동 재빌드
	implementation 'org.springframework.boot:spring-boot-devtools'
	
	// Swagger
	implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0'
	
	// MapStruct
	annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.3.Final'
	implementation 'org.mapstruct:mapstruct:1.5.3.Final'
	
	// JWT
	implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
	implementation 'org.springframework.boot:spring-boot-starter-data-redis'
	implementation 'io.jsonwebtoken:jjwt-api:0.12.3'
	implementation 'io.jsonwebtoken:jjwt-impl:0.12.3'
	implementation 'io.jsonwebtoken:jjwt-jackson:0.12.3'
	testImplementation 'org.springframework.security:spring-security-test'
	
	// PortOne
	implementation 'com.github.iamport:iamport-rest-client-java:0.2.23'
	
	// Email Send
	implementation 'org.springframework.boot:spring-boot-starter-mail'
}
```

의존성을 설정한 후에는 반드시 우클릭 > Gradle > Refresh Gradle Project를 선택해야 적용됩니다.

<br/><br/>

### application.properties

```java
# SMTP
spring.mail.host=smtp.naver.com
spring.mail.port=465
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.ssl.enable=true
spring.mail.properties.mail.smtp.ssl.trust=smtp.naver.com
````

MAIL_USERNAME과 MAIL_PASSWORD는 이메일의 

메일 > 환결설정 > POP3/SMTP 설정 > 애플리케이션 비밀번호 설정하기 에서 패스키를 설정합니다.

<br/><br/>

### MailDto.java

```java
package com.project.zipmin.dto;

import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;

import lombok.Data;

@Data
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class MailDto {

	private String from;
	private String to;
	private String subject;
	private String content;
	
}
```


### MailService.java

```java
package com.project.zipmin.service;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.mail.javamail.MimeMessageHelper;
import org.springframework.stereotype.Component;

import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.UserErrorCode;
import com.project.zipmin.dto.MailDto;

import jakarta.mail.internet.MimeMessage;
import lombok.RequiredArgsConstructor;

@Component
@RequiredArgsConstructor
public class MailService {
	
	private final JavaMailSender mailSender;
	
	@Value("${spring.mail.username}")
	private String from;
	
	public void sendEmail(MailDto mailDto) {
		
		try {
			MimeMessage mimeMessage = mailSender.createMimeMessage();
			
			MimeMessageHelper mimeMessageHelper = new MimeMessageHelper(mimeMessage, "UTF-8");
			mimeMessageHelper.setFrom(from);
			mimeMessageHelper.setTo(mailDto.getTo());
			mimeMessageHelper.setSubject(mailDto.getSubject());
			mimeMessageHelper.setText(mailDto.getContent(), true);
			
			mailSender.send(mimeMessage);
		}
		catch (Exception e) {
			throw new ApiException(UserErrorCode.USER_SEND_EMAIL_FAIL);
		}
		
	}

}
```




### UserService.java에서 사용

```java
	// 비밀번호 찾기
	public void findPassword(UserReadPasswordRequestDto userDto) {
		
		// 입력값 검증
		if (userDto == null || userDto.getUsername() == null || userDto.getEmail() == null) {
			throw new ApiException(UserErrorCode.USER_INVALID_INPUT);
		}
		
		// 사용자 조회
		User user = userRepository.findByUsernameAndEmail(userDto.getUsername(), userDto.getEmail())
				.orElseThrow(() -> new ApiException(UserErrorCode.USER_NOT_FOUND));
		
		// 토큰 만료 시간 설정
		Calendar cal = Calendar.getInstance();
		cal.setTime(new Date());
		cal.add(Calendar.MINUTE, 30);
		Date expiresAt = cal.getTime();
		
		// 토큰 설정
		String rawToken = PasswordTokenUtil.createRawToken();
		String hashToken = PasswordTokenUtil.createHashToken(rawToken);
		PasswordTokenDto tokenDto = new PasswordTokenDto();
		tokenDto.setUserId(user.getId());
		tokenDto.setToken(hashToken);
		tokenDto.setExpiresAt(expiresAt);
		PasswordToken passwordToken = tokenMapper.toEntity(tokenDto);
		tokenRepository.save(passwordToken);
		
		String domain = ServletUriComponentsBuilder.fromCurrentContextPath().build().toUriString();
		String link = domain + "/user/resetPassword.do?key=" + rawToken;

		// 메일 전송
		MailDto mailDto = new MailDto();
		mailDto.setTo(user.getEmail());
		mailDto.setSubject("집밥의민족 계정 암호 재설정");
		mailDto.setContent("안녕하세요. 아잠만님.<br>"
				+ "아래 링크를 클릭하여 새 비밀번호를 설정해주세요.<br><br>"
				+ "<a href=\"" + link + "\">" + link + "</a><br><br>"
				+ "위의 비밀번호 변경 링크는 발송 후 30분 동안 유효합니다.<br>"
				+ "30분이 지난 후에는 비밀번호 변경 링크 요청을 다시 진행해주세요.<br><br>"
				+ "집밥의민족 드림");
		
		mailService.sendEmail(mailDto);
	}
```






