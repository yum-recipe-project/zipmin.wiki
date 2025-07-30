### 형식

```
도메인_기능_상태
```

<br/><br/>

### 설명

* **도메인** : 책임 주체 및 영역
  * 예 : `USER`, `COMMENT`, `MEGAZINE` 등
* **기능/항목** : 문제의 대상 또는 기능
  * 예 : `ID`, `USERNAME` 등
* **상태** : 발생한 상황을 설명하는 키워드
  * 예 : `NOT_FOUND`, `DUPLICATED`, `INVALID`, `FAIL`, `SUCCESS` 등

<br/><br/>

### 예시 코드

| HTTP | 코드 | 설명 | 알림 문구 |
|:---:|---|---|---|
| 200/201 | COMMENT_CREATE_SUCCESS | 댓글 작성 성공 | 댓글이 성공적으로 작성되었습니다. |
| 400 | COMMENT_CREATE_FAIL | 댓글 작성 실패 | 댓굴 적성에 실패했습니다. |
| 400 | COMMENT_INVALID_INPUT | 입력값이 유효하지 않음 | 입력값이 유효하지 않습니다. |
| 401 | COMMNET_UNAHORICATED_ACCESS | 로그인되지 않은 사용자 | 로그인되지 않은 사용자입니다. |
| 401 | COMMENT_FORBIDDEN | 권한 없는 사용자의 접근 | 접근 권한이 없습니다. |
| 404 | COMMENT_NOT_FOUND | 해당 댓글을 찾을 수 없음 | 해당 댓글을 찾을 수 없습니다. |
| 409 | COMMENT_DULICATE | 댓글 중복 작성 시도 | 이미 작성된 댓글입니다. |
| 500 | INTERVAL_SERVER_ERROR | 서버 내부 오류 | 서버 내부 오류가 발생했습니다. |

