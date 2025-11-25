### 개요

PortOne V1 버전을 사용해 사용자의 실제 결제내역을 바탕으로 사이트 내 포인트 충전기능을 구현했다.
이 글에서는 환경 설정 및 구현 방법을 정리한다.  
* [[feature] PortOne이용 결제기능 구현하기 (1) 환경구성](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-PortOne%EC%9D%B4%EC%9A%A9-%EA%B2%B0%EC%A0%9C%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1)
* [[feature] PortOne이용 결제기능 구현하기 (2) 구현](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-PortOne%EC%9D%B4%EC%9A%A9-%EA%B2%B0%EC%A0%9C%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%EA%B5%AC%ED%98%84)
  
<br/><br/><br/> 


### 포트원 설정

[PortOne 개발자센터 - 결제연동 준비하기](https://developers.portone.io/opi/ko/integration/ready/readme?v=v1)

전자결제를 위해서는 포트원 회원가입 및 결제 채널 생성이 필요하다.  
해당 프로젝트에서는 테스트 채널로 진행했다.  
결제연동을 위한 포트원 설정에 대한 자세한 내용은 위 포트원 링크에서 **3. 결제대행사 채널 설정하기** 를 참고한다.  <br/><br/><br/> 
  

### 의존 설정 (build.gradle)  
포트원에서 제공하는 함수 및 객체를 사용하기 위해서 PortOne 의존성을 추가한다.  
```jsx
plugins {
	id 'java'
	id 'war'
	id 'eclipse'
	id 'org.springframework.boot' version '3.3.1'
	id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.edu'
version = '0.0.1-SNAPSHOT'

java {
	toolchain {
		languageVersion = JavaLanguageVersion.of(21)
	}
}

configurations {
	compileOnly {
		extendsFrom annotationProcessor
	}
}

repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
}

eclipse.wtp.facet {
    facet name: 'jst.web', version: '5.0'
}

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

	implementation 'jakarta.servlet:jakarta.servlet-api'
	implementation 'jakarta.servlet.jsp.jstl:jakarta.servlet.jsp.jstl-api'
	implementation 'org.glassfish.web:jakarta.servlet.jsp.jstl'
	implementation 'org.apache.tomcat.embed:tomcat-embed-jasper'
	
	implementation 'org.springframework.boot:spring-boot-devtools'
	
	implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0'
	
  annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.3.Final'
	implementation 'org.mapstruct:mapstruct:1.5.3.Final'
	
	implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
	implementation 'org.springframework.boot:spring-boot-starter-data-redis'
	implementation 'io.jsonwebtoken:jjwt-api:0.12.3'
	implementation 'io.jsonwebtoken:jjwt-impl:0.12.3'
	implementation 'io.jsonwebtoken:jjwt-jackson:0.12.3'
	testImplementation 'org.springframework.security:spring-security-test'
	
	// PortOne
	implementation 'com.github.iamport:iamport-rest-client-java:0.2.23'
	
	implementation 'org.springframework.boot:spring-boot-starter-mail'
}

tasks.named('test') {
	useJUnitPlatform()
}
```  
<br/><br/><br/> 
  
### 포트원 SDK 설치 JS 설정 (viewRecipe.jsp)  
포트원 SDK를 사용해 결제요청을 하기위해서 html에 초기화 코드를 추가한다.  
```jsx
<script src="https://cdn.iamport.kr/v1/iamport.js"></script>
```  
<br/><br/><br/> 
  
### 결제요청 JS 설정 (top-up-point-modal.js)

결제창을 띄우기 위해  JS에 해당 코드를 추가한다.  
request_pay 함수의 결제요청 파라미터는 적절히 수정한다.  

[결제요청 파라미터](https://developers.portone.io/sdk/ko/v1-sdk/javascript-sdk/payrq),
[PG사 코드](https://developers.portone.io/opi/ko/support/code-info/pg-2?v=v1)


```jsx
IMP.init("내 상점 식별코드");
IMP.request_pay(
  {
    channelKey: "{콘솔 내 연동 정보의 채널키}",
    pay_method: "card",
    merchant_uid: '주문 고유 번호',
    name: "결제명",
    amount: '값',
    buyer_name: "홍길동",
    buyer_tel: "010-4242-4242",
    buyer_addr: "서울특별시 강남구 신사동",
  },
  function (response) {
    // 결제 종료 시 호출되는 콜백 함수
  },
);
```  
<br/>
실제 프로젝트에서 결제자 데이터는 로그인 한 user의 정보를 사용한다.  
  
```jsx
/**
 * 포인트 결제 요청 함수
 */
document.addEventListener("DOMContentLoaded", function() {
    const topUpForm = document.getElementById("topUpPointForm");

	
    topUpForm.addEventListener("submit", async function(e) {
        e.preventDefault(); // 폼 제출 막기

        const ownedPoint = parseInt(document.getElementById("ownedPoint").innerText);
        const selectedRadio = document.querySelector("input[name='point']:checked");

        if (!selectedRadio) {
            alert("충전할 포인트를 선택해주세요.");
            return;
        }

        const amount = parseInt(selectedRadio.value);
        const merchantUid = `test_${Date.now()}_${Math.floor(Math.random() * 10000)}`
		
		const user = await fetchBuyer();

        // Iamport SDK 초기화
        var IMP = window.IMP;
        IMP.init("내 상점 식별코드"); 
		
		
        IMP.request_pay({
		 	channelKey:'채널키',
            pg: 'kcp.INIpayTest',
            pay_method: 'card', 
			merchant_uid: merchantUid,
            name: '포인트 충전',
            amount: amount,
            buyer_email: user.email,
            buyer_name: user.username,           
            buyer_tel: user.tel
        }, async function(response) {
            if (response.success) {
				PostPoint(response);
				
            } else {
                console.log("결제 실패:", response.error_msg);
                alert("결제에 실패했습니다: " + response.error_msg);
            }
        });
    });
});
```  
<br/><br/><br/> 

### Controller  
결제 완료 처리 시 필요한 토큰 발급과 결제내역 조회 메서드를 설정한다.  
포인트 결제/충전 메서드 내용은 추후 자세히 설명한다. 
```jsx
package com.project.zipmin.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

import com.project.zipmin.api.ApiResponse;
import com.project.zipmin.api.PaymentSuccessCode;
import com.project.zipmin.dto.PointCreateRequestDto;
import com.project.zipmin.dto.UserPointReadResponseDto;
import com.project.zipmin.service.PaymentService;
import com.siot.IamportRestClient.IamportClient;
import com.siot.IamportRestClient.exception.IamportResponseException;
import com.siot.IamportRestClient.response.IamportResponse;
import com.siot.IamportRestClient.response.Payment;

import io.jsonwebtoken.io.IOException;

@RestController
public class PaymentController {
	
	@Autowired
    private PaymentService paymentService;

    //토큰 발급용
    private final IamportClient iamportClientApi;
    
    public PaymentController() {
        this.iamportClientApi = new IamportClient("REST API 키", "REST API Secret");
    }
	
    // 포트원 실제 결제내역 조회 
    public IamportResponse<Payment> paymentLookup(String impUid) throws IamportResponseException, IOException, java.io.IOException {
        return iamportClientApi.paymentByImpUid(impUid);
    }
    
    

    // 포인트 결제/충전
    @PostMapping("/users/{id}/point")
    public ResponseEntity<?> postUserPoint(
    		@PathVariable int id,
    		@RequestBody PointCreateRequestDto pointCreateRequestDto) throws IamportResponseException, IOException, java.io.IOException{
    	
    	// 포트원 실제 결제내역 조회
        IamportResponse<Payment> iamportResponse = paymentLookup(pointCreateRequestDto.getImpUid());
        
        // 내역 검증 및 포인트 충전
        UserPointReadResponseDto pointCreateResponseDto = paymentService.verifyIamport(iamportResponse, pointCreateRequestDto);
        System.err.println("포인트충전완료:" + pointCreateResponseDto);
        
        return ResponseEntity.status(PaymentSuccessCode.PAYMENT_COMPLETE_SUCCESS.getStatus())
				.body(ApiResponse.success(PaymentSuccessCode.PAYMENT_COMPLETE_SUCCESS, pointCreateResponseDto));
    }
    	
	
	
}

```
<br/><br/><br/> 

