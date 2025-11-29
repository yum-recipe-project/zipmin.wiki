https://github.com/user-attachments/assets/e918010c-c6eb-4059-880f-9e0af07b1707

<br/><br/>

### 개요

PortOne V1 버전을 사용해 사용자의 실제 결제내역을 바탕으로 사이트 내 포인트 충전기능을 구현했다.
이 글에서는 환경 설정 및 구현 방법을 정리한다.  
* [[feature] PortOne으로 결제 기능 구현하기 (1) 환경구성](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-PortOne%EC%9C%BC%EB%A1%9C-%EA%B2%B0%EC%A0%9C-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(1)-%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1)
* [[feature] PortOne으로 결제 기능 구현하기 (2) 구현](https://github.com/yum-recipe-project/zipmin/wiki/%5Bfeature%5D-PortOne%EC%9C%BC%EB%A1%9C-%EA%B2%B0%EC%A0%9C-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-(2)-%EA%B5%AC%ED%98%84)
  
<br/><br/><br/> 

### 구현 흐름
포트원을 이용한 결제기능의 간단한 흐름이다.  

1. 결제 요청  
2. 포트원 SDK를 이용해 결제  
3. 실제 결제내역과 웹사이트상의 결제내역을 비교  
4. 변조없이 결제내역이 동일한 경우 결제완료 처리  

여기서 실제 결제처리를 포트원이 해주고, 3-4번 처리를 직접 해주어야한다.

<br/><br/><br/>

### 1. 결제 요청하기 (top-up-point-modal.js)  
**포인트 결제 요청 함수** 를 통해 아임포트 SDK 초기화/결제창을 오픈한다.

**`request_pay()`** 함수의 두 번째 인자인 **callback** 함수를 통해 결제 결과를 확인 후, 결제가 완료되었으면 결제완료 처리 후 실제로 포인트를 충전하는 **`PostPoint()`** 함수를 호출한다.  
**`PostPoint()`** 함수에서는 결제요청 data를 /users/{id}/point 로 전달한다.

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
		 	channelKey:'채널 키',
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

/**
 * 사용자 포인트를 충전하는 함수
 */
async function PostPoint(pointInfo) {
	
    try {
        const id = parseJwt(localStorage.getItem('accessToken')).id;
		
		const data = {
			user_id: id,
			imp_uid:pointInfo.imp_uid,
			amount:pointInfo.paid_amount,
			merchant_uid: pointInfo.merchant_uid,
			buyer_tel: pointInfo.buyer_tel,
			buyer_name: pointInfo.buyer_name
		};
        
		const response = await instance.post(`/users/${id}/point`, data, {
			headers: getAuthHeaders(),
		});
        
       const result = response.data;
	   
		if (result.code === 'PAYMENT_COMPLETE_SUCCESS') {
			alertPrimary('포인트가 충전되었습니다');
		    const modal = document.getElementById('topUpPointModal');
		    if (modal) {
		        const modalInstance = bootstrap.Modal.getInstance(modal);
		        if (modalInstance) {
		            modalInstance.hide();
		        }
		    }
		}
		
    }
    catch(error) {
        console.log(error);
        alertDanger('알 수 없는 오류가 발생했습니다.');
    }
}

```
<br/><br/><br/>

### 2. 결제 처리하기

### Controller (PaymentController.java)

**`PostUserPoint()`** 메서드에서는 

1. 포트원 결제내역을 조회해 실제 결제된 내역 비교
2. 결제완료 처리 후 실제 사용자 포인트 충전   

두가지 처리를 진행한다.

**`paymentLookup()`** 메서드에 주문 고유번호를 전달해 포트원 결제 단건조회 내역을 가져온다.  
해당 내역은 이후 PaymentService에 **`verifyIamport()`** 에 전달해 결제 내역 비교에 사용된다.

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
<br/>

### Service (PaymentService.java)

전달받은 iamportResponse 객체에서 getAmount() 메서드를 이용하면 실제 결제된 금액 값을 가져올 수 있다.  
인증 결제의 흐름상 결제 금액 등 정보가 고객의 브라우저 측에서 처리되므로 사용자가 결제 요청한 금액과 실제 포트원 서버에서 결제된 금액의 비교가 필요하다.  
결제요청 금액과 실제 결제 금액이 동일하면 정상적으로 결제완료된 상태임으로 사용자의 포인트 정보를 업데이트한다.

```jsx
package com.project.zipmin.service;

import java.math.BigDecimal;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.project.zipmin.api.ApiException;
import com.project.zipmin.api.PaymentErrorCode;
import com.project.zipmin.dto.PointCreateRequestDto;
import com.project.zipmin.dto.PointCreateResponseDto;
import com.project.zipmin.dto.UserPointReadResponseDto;
import com.project.zipmin.mapper.UserMapper;
import com.project.zipmin.repository.UserRepository;
import com.siot.IamportRestClient.response.IamportResponse;
import com.siot.IamportRestClient.response.Payment;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class PaymentService {
	private final UserMapper userMapper;
	private final UserRepository userRepository;
	
	@Autowired
	private UserService userService; 
	
	// 결제금액 확인 및 포인트 충전
	public UserPointReadResponseDto verifyIamport(IamportResponse<Payment> iamportResponse, PointCreateRequestDto dto) {
		
		// 실제 결제 금액
        BigDecimal actualAmount = iamportResponse.getResponse().getAmount();
        
        // 결제 선택한 금액
        int requestedAmount = dto.getAmount();
        
        if (actualAmount.compareTo(BigDecimal.valueOf(requestedAmount)) != 0) {
        	throw new ApiException(PaymentErrorCode.PAYMENT_AMOUNT_MISMATCH);
        }
        
        // 포인트 충전
        UserPointReadResponseDto responsedto = userService.addPointToUser(dto.getUserId(), requestedAmount);
		
		return responsedto;
	}
	
}
	
```