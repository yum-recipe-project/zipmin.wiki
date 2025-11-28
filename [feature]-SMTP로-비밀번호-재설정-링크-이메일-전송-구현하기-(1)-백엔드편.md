### 잃어버린 비밀번호를 어떻게 찾지?

비밀번호를 찾는 방식은 여러 가지가 있지만 대표적으로 다음 세 가지가 많이 사용됩니다.

1. 임시 비밀번호를 발급해 일시적으로 로그인하도록 하는 방식
2. 비밀번호 재설정 링크를 생성해 이메일로 전달하는 방식
3. 이메일로 인증코드를 보내고 해당 코드가 일치하면 비밀번호를 재설정하는 방식

이 중에서 보안성과 사용자 경험을 고려해 **비밀번호 재설정 링크를 이메일로 보내는 방식**을 선택했습니다.

<br/><br/>

### 네이버 메일 SMTP 설정

네이버 메일 SMTP를 설정하는 방법은 다음과 같습니다.

1. 네이버 메일에 로그인한 후 **환경설정 > POP3/SMTP 설정** 메뉴로 이동합니다.
2. **POP3/SMTP 사용** 항목을 **사용함**으로 설정하고 저장합니다.
3. 화면 하단에 표시되는 **계정 정보, SMTP 서버 주소, SMTP 포트 번호**는 이후 SMTP 설정 시 사용하므로 반드시 확인해 둡니다.

이제 네이버 계정의 보안 설정으로 이동하여 SMTP 전용 비밀번호를 별도로 생성해야 합니다.

1. **보안설정 > 2단계 인증** 메뉴로 이동합니다.
2. 인증에 사용할 기기를 선택하고 다음 버튼을 누르면 앱 비밀번호 생성 화면이 나옵니다.
3. 애플리케이션 종류를 아무거나 선택해도 되며 **생성하기** 버튼을 누르면 비밀번호가 생성됩니다.

이 비밀번호는 SMTP 로그인 시 사용할 전용 비밀번호입니다.

<br/><br/>

### 의존 설정 (build.gradle)

네이버 SMTP를 통해 메일을 전송하려면 Spring Boot 프로젝트에 메일 관련 의존성을 추가해야 합니다.

```java
implementation 'org.springframework.boot:spring-boot-starter-mail'
```

의존성을 설정한 후에는 반드시 **우클릭 > Gradle > Refresh Gradle Project**를 선택해야 정상적으로 적용됩니다.

<br/><br/>

### application.properties

네이버 메일 전송을 위한 설정입니다.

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

`MAIL_USERNAME` 에는 사용할 네이버 아이디를 입력하고 `MAIL_PASSWORD` 에는 네이버 보안 설정에서 생성한 앱 비밀번호를 입력합니다. 해당 변수들은 외부의 노출되지 않도록 주의해야 합니다.

<br/><br/>

### MailDto.java

메일 전송에 필요한 기본 정보를 담는 DTO 입니다.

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

<br/><br/>

### MailService.java

JavaMailSender를 사용해 실제로 이메일을 전송하는 클래스입니다. DTO로 받은 내용을 바탕으로 MimeMessage를 생성하고 SMTP 서버를 통해 메일을 발송합니다.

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

<br/><br/>

### 비밀번호 재설정 토큰 테이블 정의

비밀번호 재설정을 위한 인증 토큰 정보를 저장하는 테이블입니다. 사용자 계정과 연결되며 일정 시간이 지나면 만료되는 방식으로 활용됩니다.

```sql
CREATE TABLE password_token (
    id number primary key,
    token varchar2(64) not null,
    expires_at date not null,
    user_id number not null
);
alter table password_token
    add constraint const_password_token_user foreign key(user_id)
    references users(id) on delete cascade;
create sequence seq_password_token_id
    increment by 1
    start with 1
    minvalue 1
    nomaxvalue
    nocycle
    nocache;
commit;
```

<br/><br/>

### PasswordToken.java

비밀번호 재설정을 위해 발급된 토큰을 관리하는 엔티티입니다.

```java
package com.project.zipmin.entity;

import java.util.Date;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.SequenceGenerator;
import jakarta.persistence.Table;
import lombok.AccessLevel;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Builder
@Entity
@Table(name = "PASSWORD_TOKEN")
public class PasswordToken {

	@Id
	@GeneratedValue(generator = "seq_password_token_id")
	@SequenceGenerator(name = "seq_password_token_id", sequenceName = "SEQ_PASSWORD_TOKEN_ID", allocationSize = 1)
	private int id;
	
	private String token;
	private Date expiresAt;
	
	// private int userId;
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "USER_ID")
	private User user;
	
}
```

<br/><br/>

### PasswordTokenDTO.java

```java
package com.project.zipmin.dto;

import java.util.Date;

import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;

import lombok.Data;

@Data
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class PasswordTokenDto {
	
	private int id;
	private String token;
	private Date expiresAt;
	private int userId;
	
}
```

<br/><br/>

### PasswordTokenMapper.java

```java
package com.project.zipmin.mapper;

import org.mapstruct.Mapper;
import org.mapstruct.Mapping;

import com.project.zipmin.dto.ChompCreateRequestDto;
import com.project.zipmin.dto.ChompCreateResponseDto;
import com.project.zipmin.dto.ChompReadResponseDto;
import com.project.zipmin.dto.EventCreateRequestDto;
import com.project.zipmin.dto.EventCreateResponseDto;
import com.project.zipmin.dto.EventReadResponseDto;
import com.project.zipmin.dto.EventUpdateRequestDto;
import com.project.zipmin.dto.EventUpdateResponseDto;
import com.project.zipmin.dto.MegazineCreateRequestDto;
import com.project.zipmin.dto.MegazineCreateResponseDto;
import com.project.zipmin.dto.MegazineReadResponseDto;
import com.project.zipmin.dto.MegazineUpdateResponseDto;
import com.project.zipmin.dto.PasswordTokenDto;
import com.project.zipmin.dto.VoteCreateRequestDto;
import com.project.zipmin.dto.VoteCreateResponseDto;
import com.project.zipmin.dto.VoteReadResponseDto;
import com.project.zipmin.dto.VoteUpdateRequestDto;
import com.project.zipmin.dto.VoteUpdateResponseDto;
import com.project.zipmin.entity.Chomp;
import com.project.zipmin.entity.PasswordToken;

@Mapper(componentModel = "spring")
public interface PasswordTokenMapper {
	
	@Mapping(target = "user.id", source = "userId")
	PasswordToken toEntity(PasswordTokenDto tokenDto);
	
	@Mapping(target = "userId", source = "user.id")
	PasswordTokenDto toDto(PasswordToken token);
	
}
```

<br/><br/>

### PasswordTokenRespository.java

```java
package com.project.zipmin.repository;

import com.project.zipmin.entity.PasswordToken;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface PasswordTokenRepository extends JpaRepository<PasswordToken, Integer> {
	Optional<PasswordToken> findByToken(String token);
}
```

<br/><br/>

### PasswordTokenUtil.java

```java
package com.project.zipmin.util;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.util.Base64;

public class PasswordTokenUtil {
	
	private static final SecureRandom RANDOM = new SecureRandom();
	
	public static String createRawToken() {
		byte[] bytes = new byte[32];
		RANDOM.nextBytes(bytes);
		return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
	}
	
	public static String createHashToken(String raw) {
		MessageDigest md = null;
		try {
			md = MessageDigest.getInstance("SHA-256");
		} catch (NoSuchAlgorithmException e) {
			e.printStackTrace();
		}
		byte[] digest = md.digest(raw.getBytes(StandardCharsets.UTF_8));
		StringBuilder sb = new StringBuilder();
		for (byte b : digest) sb.append(String.format("%02x", b));
		return sb.toString();
	}

}
```

<br/><br/>

### UserController.java

```java
	// 사용자 이메일 검증
	@PostMapping("/users/check-email")
	public ResponseEntity<?> checkEmail(
			@Parameter(description = "비밀번호 조회 요청 정보") @RequestBody UserReadPasswordRequestDto userRequestDto) {
		
		UserReadResponseDto userResponseDto = userService.readUserByUsernameAndEmail(userRequestDto);		
		
		return ResponseEntity.status(UserSuccessCode.USER_READ_SUCCESS.getStatus())
				.body(ApiResponse.success(UserSuccessCode.USER_READ_SUCCESS, userResponseDto));
	}

	// 비밀번호 토큰 검증
	@GetMapping("/users/check-token")
	public ResponseEntity<?> checkToken(@RequestHeader("Authorization") String authorization) {
		
		// 토큰 추출
		if (authorization == null || !authorization.startsWith("Bearer ")) {
			throw new ApiException(UserErrorCode.USER_TOKEN_MISSING);
		}
        String token = authorization.substring(7);
        
        userService.checkToken(token);
		
        return ResponseEntity.status(UserSuccessCode.USER_VALID_TOKEN.getStatus())
				.body(ApiResponse.success(UserSuccessCode.USER_VALID_TOKEN, null));
	}


	// 사용자 비밀번호 조회
	@PostMapping("/users/find-password")
	public ResponseEntity<?> findPassword(
			@Parameter(description = "비밀번호 조회 요청 정보") @RequestBody UserReadPasswordRequestDto userDto) {
		
		// 비밀번호 조회
		userService.findPassword(userDto);
		
		return ResponseEntity.status(UserSuccessCode.USER_READ_PASSWORD_SUCCESS.getStatus())
				.body(ApiResponse.success(UserSuccessCode.USER_READ_PASSWORD_SUCCESS, null));
	}


	// 사용자 비밀번호 수정
	@PatchMapping("/users/password")
	public ResponseEntity<?> changePassword(
			@RequestHeader("Authorization") String authorization,
			@Parameter(description = "사용자 비밀번호 수정 요청 정보") @RequestBody UserPasswordUpdateRequestDto userRequestDto) {
		
		// 토큰 추출
		if (authorization == null || !authorization.startsWith("Bearer ")) {
			throw new ApiException(UserErrorCode.USER_TOKEN_MISSING);
		}
		String token = authorization.substring(7);
		userRequestDto.setToken(token);
		
		userService.updatePassword(userRequestDto);
		
		return ResponseEntity.status(UserSuccessCode.USER_UPDATE_PASSWORD_SUCCESS.getStatus())
				.body(ApiResponse.success(UserSuccessCode.USER_UPDATE_PASSWORD_SUCCESS, null));
	}
```

<br/><br/>

### UserService.java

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

```java
	// 사용자 비밀번호 수정
	public void updatePassword(UserPasswordUpdateRequestDto userDto) {
		
		// 토큰 조회
		PasswordToken token = tokenRepository.findByToken(PasswordTokenUtil.createHashToken(userDto.getToken()))
				.orElseThrow(() ->  new ApiException(UserErrorCode.USER_TOKEN_INVALID));
		
		// 만료 여부 확인
		if (!token.getExpiresAt().after(new Date())) {
			throw new ApiException(UserErrorCode.USER_TOKEN_EXPIRED);
		}
		
		// 비밀번호 수정
		User user = token.getUser();
		user.setPassword(passwordEncoder.encode(userDto.getPassword()));
		try {
			userRepository.save(user);
		}
		catch (Exception e) {
			throw new ApiException(UserErrorCode.USER_UPDATE_FAIL);
		}
		
		// 토큰 만료
		token.setExpiresAt(new Date());
		try {
			tokenRepository.save(token);
		}
		catch (Exception e) {
			throw new ApiException(UserErrorCode.USER_TOKEN_UPDATE_FAIL);
		}
		
	}
```

<br/>

### UserReadPasswordRequestDto.java

```java
package com.project.zipmin.dto;

import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;

import jakarta.validation.constraints.NotBlank;
import lombok.Data;

@Data
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class UserReadPasswordRequestDto {
	
	private String username;
	private String email;
	
}
```



<br/><br/>

### find-password-result.js

find account 페이지에서 이메일을 정상적으로 검증하고 넘어왔는지 확인
그리고 만약 그렇다면 find account에서 세션 스토리지에 저장해서 넘겨준 아이디랑 이메일을 기반으로 백엔드 저거 호출함

```java
/**
 * 이메일 검증을 확인하는 함수
 */
document.addEventListener('DOMContentLoaded', function() {
	const isEmailChecked = sessionStorage.getItem('emailChecked') === 'true';
	if (!isEmailChecked) {
		location.href = '/user/findAccount.do?mode=password';
		return;
	}
});

/**
 * 사용자의 비밀번호를 찾는 함수
 */
document.addEventListener('DOMContentLoaded', function() {
	
	// 비밀번호 찾기 폼
	const form = document.getElementById('sendEmailForm');
	
	form.addEventListener('submit', async function(event) {
		event.preventDefault();
		
		try {
			const data = {
				username: sessionStorage.getItem('username-email').split('-')[0],
				email: sessionStorage.getItem('username-email').split('-')[1]
			}
			
			const response = await fetch('/users/find-password', {
				method: 'POST',
				headers: getAuthHeaders(),
				body: JSON.stringify(data)
			});
			
			const result = await response.json();
			
			if (result.code === 'USER_READ_PASSWORD_SUCCESS') {
				alert('이메일로 비밀번호 변경 링크가 전송되었습니다.');
			}
			else if (result.code === 'USER_SEND_EMAIL_FAIL') {
				alertDanger('이메일 전송에 실패했습니다.');
			}
			else if (result.code === 'USER_INVALID_INPUT') {
				alertDanger('입력값이 유효하지 않습니다.');
			}
			else if (result.code === 'USER_NOT_FOUND') {
				alertDanger('해당 사용자를 찾을 수 없습니다.');
			}
			else if (result.code === 'INTERNAL_SERVER_ERROR') {
				alertDanger('서버 내부에서 오류가 발생했습니다.');
			}
		}
		catch(error) {
			console.log(error);
		}
	});
});
```




### reset-password.js

```js
/**
 * 비밀번호 초기화 토큰을 검증하는 함수
 */
document.addEventListener('DOMContentLoaded', async function() {
	
	// 토큰 검증
	try {
		const token = new URLSearchParams(window.location.search).get('key');
		
		const response = await fetch(`/users/check-token`, {
			method: 'GET',
			headers: {
				'Content-Type': 'application/json',
				'Authorization': `Bearer ${token}`
			}
		});
		
		const result = await response.json();
		
		if (result.code === 'USER_VALID_TOKEN') {
			return;
		}
		else if (result.code === 'USER_TOKEN_MISSING') {
			location.href = '/user/passwordTokenExpired.do';
		}
		else if (result.code === 'USER_TOKEN_INVALID') {
			location.href = '/user/passwordTokenExpired.do';
		}
		else if (result.code === 'USER_TOKEN_EXPIRED') {
			location.href = '/user/passwordTokenExpired.do';
		}
		else if (result.code === 'INTERNAL_SERVER_ERROR') {
			alert('서버 내부에서 오류가 발생했습니다.');
			location.href = '/';
		}
	}
	catch(error) {
		console.log(error);
	}
	
});





/**
 * 폼값을 실시간으로 검증하는 함수
 */
document.addEventListener('DOMContentLoaded', function() {
	
	// 비밀번호 초기화 폼
	const form = document.getElementById('resetPasswordForm');
	
	// 새 비밀번호 실시간 검사
	form.newPassword.addEventListener('blur', function() {
		const isNewPasswordEmpty = this.value.trim() === '';
		this.classList.toggle('danger', isNewPasswordEmpty);
		document.querySelector('.new_password_field p').style.display = isNewPasswordEmpty ? 'block' : 'none';
	});
	
	// 비밀번호 확인 실시간 검사
	form.checkPassword.addEventListener('blur', function() {
		const isCheckPasswordEmpty = this.value.trim() === '';
		this.classList.toggle('danger', isCheckPasswordEmpty);
		document.querySelector('.check_password_field p:nth-of-type(1)').style.display = isCheckPasswordEmpty ? 'block' : 'none';
		if (document.querySelector('.check_password_field p:nth-of-type(2)').style.display === 'block') {
			form.newPassword.classList.remove('danger');
			document.querySelector('.check_password_field p:nth-of-type(2)').style.display = 'none';
		} 
	});
	
});





/**
 * 비밀번호를 초기화하는 함수
 */
document.addEventListener('DOMContentLoaded', function() {
	
	// 비밀번호 초기화 폼
	const form = document.getElementById('resetPasswordForm');
	form.addEventListener('submit', async function(event) {
		event.preventDefault();
		let isValid = true;
		
		if (form.checkPassword.value.trim() === '') {
			form.checkPassword.classList.add('danger');
			document.querySelector('.check_password_field p:nth-of-type(1)').style.display = 'block';
			form.checkPassword.focus();
			isValid = false;
		}

		if (form.newPassword.value.trim() === '') {
			form.newPassword.classList.add('danger');
			document.querySelector('.new_password_field p').style.display = 'block';
			form.newPassword.focus();
			isValid = false;
		}
		
		if (form.newPassword.value.trim() !== form.checkPassword.value.trim()) {
			form.newPassword.classList.add('danger');
			form.checkPassword.classList.add('danger');
			document.querySelector('.check_password_field p:nth-of-type(2)').style.display = 'block';
			isValid = false;
		}
		
		// 비밀번호 변경
		if (isValid) {
			try {
				const token = new URLSearchParams(window.location.search).get('key');
				
				const data = {
					password: form.newPassword.value.trim()
				}
				
				const response = await fetch(`/users/password`, {
					method: 'PATCH',
					headers: {
						'Content-Type': 'application/json',
						'Authorization': `Bearer ${token}`
					},
					body: JSON.stringify(data)
				});
				
				const result = await response.json();
				
				if (result.code === 'USER_UPDATE_PASSWORD_SUCCESS') {
					alert('비밀번호가 성공적으로 변경되었습니다.');
					location.href = '/user/login.do';
				}
				else if (result.code === 'USER_TOKEN_MISSING') {
					location.href = '/user/passwordTokenExpired.do';
				}
				else if (result.code === 'USER_TOKEN_INVALID') {
					location.href = '/user/passwordTokenExpired.do';
				}
				else if (result.code === 'USER_TOKEN_EXPIRED') {
					location.href = '/user/passwordTokenExpired.do';
				}
				else if (result.code === 'USER_UPDATE_FAIL') {
					alertDanger('비밀번호 변경에 실패했습니다.');
				}
				else if (result.code === 'USER_TOKEN_UPDATE_FAIL') {
					alertDanger('비밀번호 변경에 실패했습니다.');
				}
				else if (result.code === 'INTERNAL_SERVER_ERROR') {
					alert('서버 내부에서 오류가 발생했습니다.');
					location.href = '/';
				}
			}
			catch (error) {
				console.log(error);
			}
		}
	});
	
});
```



토큰 검사하는 것도 추가해야함