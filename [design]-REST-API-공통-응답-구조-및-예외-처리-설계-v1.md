### 개요

프로젝트 초기에는 필요한 데이터만 우선적으로 처리하며 DTO를 반환하거나 상태 코드만 던지는 식으로 API를 구현했다.<br/>
하지만 점차 기능이 늘어나면서 API의 반환 형식이 각기 달라지고 응답 구조가 일관되지 않았다.<br/>

이를 해결하기 위해 공통 응답 포맷을 정의하고, 프론트엔드에서는 code 값을 기준으로 분기하도록 구조를 통일했다.<br/>
이 글에서는 Spring 기반 REST API의 응답 구조를 어떻게 통일했는지, 그리고 전역 예외 처리와 공통 컴포넌트를 어떻게 설계했는지 정리해본다.

* [[design] REST API 공통 응답 구조 및 예외 처리 설계 v1](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdesign%5D-REST-API-%EA%B3%B5%ED%86%B5-%EC%9D%91%EB%8B%B5-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%EC%84%A4%EA%B3%84-v1)
* [[design] REST API 공통 응답 구조 및 예외 처리 설계 v2](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdesign%5D-REST-API-%EA%B3%B5%ED%86%B5-%EC%9D%91%EB%8B%B5-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%EC%84%A4%EA%B3%84-v2)

<br/>

### 공통 응답 DTO

```java
@Data
@NoArgsConstructor
@ToString
public class ApiResponse<T> {
    private String code;
    private String message;
    private T data;

    public ApiResponse(String code, String message, T data) {
        this.code = code;
        this.message = message;
        this.data = data;
    }

    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>("SUCCESS", "요청이 정상 처리되었습니다.", data);
    }

    public static <T> ApiResponse<T> of(String code, String message, T data) {
        return new ApiResponse<>(code, message, data);
    }

    public static <T> ApiResponse<T> error(String code, String message) {
        return new ApiResponse<>(code, message, null);
    }
}
```

<br/>

### 커스텀 예외 클래스

단순히 예외를 던지는 것이 아니라 무슨 문제인지를 코드로 설명하기 위한 클래스

```java
public class ApiException extends RuntimeException {
    private final String code;

    public ApiException(String code, String message) {
        super(message);
        this.code = code;
    }

    public String getCode() {
        return code;
    }
}
```

<br/>

### 전역 예외 처리기 등록

예외가 발생했을 때 매번 컨트롤러에서 try-catch를 사용하지 않아도, 에러가 나면 자동으로 처리해주는 글로벌 처리기

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ApiResponse<?>> handleApiException(ApiException e) {
        return ResponseEntity.badRequest()
                .body(ApiResponse.error(e.getCode(), e.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<?>> handleUnexpected(Exception e) {
        e.printStackTrace();
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("INTERNAL_SERVER_ERROR", "알 수 없는 오류가 발생했습니다."));
    }
}
```

<br/>

### 컨트롤러에서 사용

```java
@GetMapping("/users/check-username")
public ResponseEntity<?> checkUsername(@RequestParam String username) {
    if (username == null || username.trim().isEmpty()) {
        throw new ApiException("INVALID_PARAM", "아이디는 필수 입력값입니다.");
    }

    boolean exists = userService.isUsernameDuplicated(username);
    if (exists) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(ApiResponse.of("USERNAME_DUPLICATED", "사용 중인 아이디입니다.", Map.of("available", false)));
    }

    return ResponseEntity.status(HttpStatus.OK)
            .body(ApiResponse.success(Map.of("available", true)));
}
```

<br/>

### 응답 예시

```
{
     "code": “SUCCESS",
     "message": "요청이 정상 처리되었습니다.”,
     "data": {
          "available": true
     }
}
```

```
{
     "code": “INVALID_PARAM”,
     "message": “아이디는 필수 입력값입니다.”,
     “data": null
}
```







