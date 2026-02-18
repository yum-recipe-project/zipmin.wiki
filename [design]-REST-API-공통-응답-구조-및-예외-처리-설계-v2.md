### 개요

앞서 <a href="https://github.com/yum-recipe-project/zipmin/wiki/%5Bdesign%5D-REST-API-%EA%B3%B5%ED%86%B5-%EC%9D%91%EB%8B%B5-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%EC%84%A4%EA%B3%84-v1">REST API 공통 응답 구조 및 예외 처리 설계 v1</a>에서는 공통 응답 DTO와 커스텀 예외 클래스, 전역 예외 처리기를 구성해 컨트롤러에서 일관된 방식으로 응답하거나 예외를 던질 수 있도록 했다. 예상하지 못한 예외는 전역 예외 처리기를 통해 공통 형식으로 처리되도록 했고, 이를 통해 기본적인 일관성은 확보할 수 있었다.<br/>

하지만 매번 응답 시 code와 message를 직접 작성해야 했고, 이로 인해 응답 형식이 지저분해지고 관리도 어려워졌다.
이에 따라 v2에서는 Code 인터페이스를 도입하고, 도메인별로 SuccessCode, ErrorCode enum을 분리해 응답 코드 관리와 예외 처리를 보다 체계적이고 유지보수하기 쉬운 구조로 개선했다.

<br/>

### 왜 이렇게 구상하는가

Spring REST API 개발에서 중요한 건 일관된 응답이다.

```
 {
      "code": “SUCCESS",
      "message": "요청이 정상 처리되었습니다.”,
      "data": {
           "available": true
      }
 }
```

응답을 항상 이런 구조로 유지하려고 한다. 이를 위해 아래 구성으로 설계한다 :

* ApiResponse<T> : 공통 응답 DTO (성공/실패 모두 사용)
* ApiException : 우리가 직접 던지는 비즈니스 예외
* ErrorCode, SuccessCode enum : 코드, 메시지, 상태코드를 관리
* @RestControllerAdvice : 전역 예외 핸들러
* Controller에서 간단하게 throw new ApiException(…) 만으로 처리

<br/>

### 흐름 요약

[사용자 요청] → [Controller] → [문제 발생] → throw new ApiException(code) → 그 외 예상하지 못한 예외는 [GlobalExceptionHandler]에서 처리 → JSON 응답 반환

<br/>

### 공통 인터페이스

```java
public interface Code {
    String getCode();
    String getMessage();
    HttpStatus getStatus();
}
```

<br/>

### 각 도메인별 에러 코드 Enum

**네이밍 규칙 : 도메인형_기능_상태**
* 에러의 책임 주체나 영역(Domain)을 명시 → 예 : USER, AUTH, BOARD, FILE 등
* 기능 또는 항목 : 아이디, 비밀번호, 권한 등
* 상태 : NOT_FOUND, DUPLICATED, INVALID, EXPIRED 등

```java
@Getter
@RequiredArgsConstructor
public enum BoardErrorCode implements Code {

    BOARD_INVALID_INPUT(HttpStatus.BAD_REQUEST, "입력값이 유효하지 않음"),
    BOARD_UNAUTHORIZED(HttpStatus.UNAUTHORIZED, "로그인되지 않은 사용자"),
    BOARD_FORBIDDEN(HttpStatus.FORBIDDEN, "권한 없는 사용자"),

    BOARD_READ_FAIL(HttpStatus.BAD_REQUEST, "게시물 조회 실패"),
    BOARD_READ_LIST_FAIL(HttpStatus.BAD_REQUEST, "게시물 목록 조회 실패"),
    BOARD_CREATE_FAIL(HttpStatus.BAD_REQUEST, "게시물 작성 실패"),
    BOARD_UPDATE_FAIL(HttpStatus.BAD_REQUEST, "게시물 수정 실패"),
    BOARD_DELETE_FAIL(HttpStatus.BAD_REQUEST, "게시물 삭제 실패"),

    BOARD_UNKNOWN_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "처리되지 않은 서버 내부 오류");

    private final HttpStatus status;
    private final String message;

    @Override
    public String getCode() {
        return this.name();
    }
}
```

<br/>

### 각 도메인별 성공 코드 Enum

```java
@Getter
@RequiredArgsConstructor
public enum BoardSuccessCode implements Code {

    BOARD_READ_SUCCESS(HttpStatus.BAD_REQUEST, "게시물 조회 성공"),
    BOARD_READ_LIST_SUCCESS(HttpStatus.BAD_REQUEST, "게시물 목록 조회 성공"),
    BOARD_CREATE_SUCCESS(HttpStatus.BAD_REQUEST, "게시물 작성 성공"),
    BOARD_UPDATE_SUCCESS(HttpStatus.BAD_REQUEST, "게시물 수정 성공"),
    BOARD_DELETE_SUCCESS(HttpStatus.BAD_REQUEST, "게시물 삭제 성공");

    private final HttpStatus status;
    private final String message;

    @Override
    public String getCode() {
        return this.name();
    }
}
```



```java
@Getter
@RequiredArgsConstructor
public enum UserSuccessCode implements Code {

    // 회원가입
    USER_SIGNUP_SUCCESS(HttpStatus.CREATED, "회원가입에 성공했습니다."),
    USER_USERNAME_AVAILABLE(HttpStatus.OK, "사용 가능한 아이디입니다."),

    // 로그인
    USER_LOGIN_SUCCESS(HttpStatus.OK, "로그인에 성공했습니다."),
    USER_LOGOUT_SUCCESS(HttpStatus.OK, "로그아웃에 성공했습니다."),
    USER_FIND_USERNAME_SUCCESS(HttpStatus.OK, "아이디를 찾았습니다."),
    USER_FIND_PASSWORD_SUCCESS(HttpStatus.OK, "임시 비밀번호를 발급하였습니다."),

    // 회원 정보
    USER_PROFILE_UPDATE_SUCCESS(HttpStatus.OK, "회원 정보가 수정되었습니다."),
    USER_DELETE_SUCCESS(HttpStatus.OK, "회원 탈퇴가 완료되었습니다.");

    private final HttpStatus status;
    private final String message;

    @Override
    public String getCode() {
        return this.name();
    }
}
```

<br/>

### 공통 응답 DTO

```java
@Data
@AllArgsConstructor
public class ApiResponse<T> {
    private String code;
    private String message;
    private T data;

    public static <T> ApiResponse<T> success(Code code, T data) {
        return new ApiResponse<>(code.getCode(), code.getMessage(), data);
    }

    public static <T> ApiResponse<T> error(Code code) {
        return new ApiResponse<>(code.getCode(), code.getMessage(), null);
    }
}
```

<br/>

### 커스텀 예외 클래스

```java
public class ApiException extends RuntimeException {
    private final Code code;

    public ApiException(Code code) {
        super(code.getMessage());
        this.code = code;
    }

    public Code getCode() {
        return code;
    }
}
```

<br/>

### 전역 예외 처리기

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ApiResponse<?>> handleApiException(ApiException e) {
        Code code = e.getCode();
        return ResponseEntity.status(code.getStatus())
                .body(ApiResponse.error(code));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<?>> handleUnexpected(Exception e) {
        return ResponseEntity.status(ErrorCode.INTERNAL_SERVER_ERROR.getStatus())
                .body(ApiResponse.error(ErrorCode.INTERNAL_SERVER_ERROR));
    }
}
```

<br/>

### 컨트롤러에서 사용

```java
// 아이디 중복확인
@GetMapping("/users/check-username")
public ResponseEntity<?> checkUsername(@RequestParam String username) {

    // 입력값이 올바르지 않습니다.
    if (username == null || username.trim().isEmpty()) {
        throw new ApiException(UserErrorCode.USER_INVALID_PARAM);
    }

    // 이미 사용 중인 아이디입니다.
    boolean exists = userService.isUsernameDuplicated(username);
    if (exists) {
        throw new ApiException(UserErrorCode.USER_USERNAME_DUPLICATED);
    }

    // 사용 가능한 아이디입니다.
    return ResponseEntity.status(UserSuccessCode.USER_USERNAME_AVAILABLE.getStatus())
            .body(ApiResponse.success(UserSuccessCode.USER_USERNAME_AVAILABLE, null));
}
```

```java
throw new ApiException(BoardErrorCode.BOARD_READ_FAIL);
```

```java
return ResponseEntity.status(BoardSuccessCode.BOARD_READ_SUCCESS.getStatus())
        .body(ApiResponse.success(BoardSuccessCode.BOARD_READ_SUCCESS, boardReadResponseDto));
```



<br/>

### 응답 예시

```
HTTP/1.1 200 OK
Content-Type: application/json

 {
      "code": “BOARD_READ_SUCCESS",
      "message": "게시판 조회 성공”,
      "data": {
           "id": 1,
           "title": "제목입니다",
           "content": "게시글 내용을 작성할게요",
           "user_id": 4
      }
 }
```

```
GET /boards/1 HTTP/1.1
Content-Type: application/json

{
      id: 1
}
```


