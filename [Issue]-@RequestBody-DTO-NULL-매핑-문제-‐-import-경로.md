### 문제 상황

프론트엔드에서 fetch 함수를 통해 댓글 작성 데이터를 JSON으로 잘 전송했음에도 불구하고 백엔드의 컨트롤러에서 `@RequestBody`로 받은 DTO 객체의 모든 값이 null로 출력되는 문제가 발생했다.

프론트엔드에서 댓글 작성 요청을 다음과 같이 JSON 형태로 전송했다.

```javascript
fetch(`http://localhost:8586/megazines/${megazineId}/comments`, {
	method: "POST",
	headers: {
		"Content-Type": "application/json"
	},
	body: JSON.stringify({
		content: document.getElementById("writeCommentContent").value.trim(),
		tablename: "chomp_megazine",
		recodenum: Number(megazineId),
	})
})
```

컨트롤러에서는 다음과 같이 DTO로 데이터를 받으려고 했다.

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class CommentRequestDTO {
	private String content;
	private String tablename;
	private int recodenum;
}
```

```java
@PostMapping("/megazines/{megazineId}/comments")
	public ResponseEntity<Map<String, Object>> writeMegazineComment(
	        @PathVariable int megazineId,
	        @RequestBody CommentRequestDTO commentDTO) {

		System.err.println(commentDTO);
	}
```

하지만 실행 시 DTO의 필드가 모두 null로 출력되었다. 분명 RequestBody 매핑에 필요한 조건들은 모두 갖추고 있었다.

* 객체의 필드명과 JSON 데이터의 이름이 동일했고,
* 기본 생성자와 Getter/Setter도 DTO에 잘 정의되어 있었다.

눈에 보이는 문제는 전혀 없었기 때문에 원인을 모르겠어서 한참 헤맸다.

<br/>

### 문제 해결

에러의 원인이 무엇인지 결론부터 말하자면 @RequestBody의 어노테이션 import를 잘못했다...

다음 어노테이션은 Swagger 문서 생성을 위한 것이다.

```java
import io.swagger.v3.oas.annotations.parameters.RequestBody;
```

그러므로 객체 매핑을 위해서는 반드시 다음 경로의 어노테이션은 import해야 한다.

```java
import org.springframework.web.bind.annotation.RequestBody;
```

이런 실수는 자동 완성 시 무심코 다른 위치의 클래스를 가져오면서 발생할 수 있으므로 항상 import 경로를 명확히 확인해야 한다.