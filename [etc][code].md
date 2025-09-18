```java
/**
 * 접근 권한을 설정하는 함수
 */
document.addEventListener('DOMContentLoaded', async function() {
	
	try {
		await instance.get('/dummy');
	}
	catch (error) {
		redirectToLogin('/');
	}
	
});
```





```java
catch (error) {
	const code = error?.response?.data?.code;
	
	if (code === 'COMMENT_DELETE_FAIL') {
		alertDanger('댓글 삭제에 실패했습니다.');
	}
	else if (code === 'COMMENT_INVALID_INPUT') {
		alertDanger('입력값이 유효하지 않습니다.');
	}
	else if (code === 'COMMENT_UNAUTHORIZED_ACCESS') {
		alertDanger('로그인되지 않은 사용자입니다.');
	}
	else if (code === 'COMMENT_FORBIDDEN') {
		alertDanger('접근 권한이 없습니다.');
	}
	else if (code === 'COMMENT_NOT_FOUND') {
		alertDanger('해당 댓글을 찾을 수 없습니다.');
	}
	else if (code == 'INTERNAL_SERVER_ERROR') {
		alertDanger('서버 내부에서 오류가 발생했습니다.');
	}
	else {
		alertDanger('알 수 없는 오류가 발생했습니다.');
		console.log(error);
	}
}
```