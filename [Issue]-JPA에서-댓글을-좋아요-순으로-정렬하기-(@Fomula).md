### 정보

* 날짜: 2025.04.03
* 작성자: 정하림

<br/>

### 개요

댓글을 좋아요 수 기준으로 정렬하려고 했으나 JPA에서 `GROUP BY`, `JOIN`, `FETCH` 등을 조합하면서 예상치 못한 오류가 발생했다.<br/>
이 과정에서 `@Fomula`라는 Hibernate 어노테이션을 알게 되어 이를 기록하고자 한다.

<br/>

### 문제 상황

처음에는 JPQL로 다음과 같은 쿼리를 작성했다.

```java
@Data
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Builder
@Entity
@Table(name = "COMMENTS")
public class Comment {
	@Id
	@GeneratedValue(generator = "seq_comments_id")
	@SequenceGenerator(name = "seq_comments_id", sequenceName = "SEQ_COMMENTS_ID", allocationSize = 1)
	private int id;
	private Date postdate;
	private String content;
	private String tablename;
	private int recodenum;
	
	// private String user_id;
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "USER_ID")
	private User user;
	
	// private int comm_id;
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "COMM_ID")
	private Comment comment;

	@OneToMany(mappedBy = "comment", cascade = CascadeType.ALL)
	private List<Comment> subcomment = new ArrayList<Comment>();
}
```

```java
public interface CommentRepository extends JpaRepository<Comment, Integer> {
	@Query("SELECT c FROM Comment c " +
		       "LEFT JOIN c.user u " +
		       "LEFT JOIN c.comment " +
		       "LEFT JOIN Like l ON l.recodenum = c.id AND l.tablename = 'comments' " +
		       "WHERE c.tablename = :tablename AND c.recodenum = :recodenum " +
		       "GROUP BY c " +
		       "ORDER BY COUNT(l) DESC, c.id ASC")
	List<Comment> findAllByTablenameAndRecodenumOrderByLikecount(
	    @Param("tablename") String tablename,
	    @Param("recodenum") int recodenum);
}
```
하지만 실행 시 다음과 같은 Oracle 에러가 발생했다.

```
oracle.jdbc.OracleDatabaseException: ORA-00979: GROUP BY 표현식이 아닙니다
```

이는 `GROUP BY` 절에 JPQL의 `SELECT`에 포함된 모든 필드가 포함되지 않아서 발생하는 오류였다. Oracle은 이 부분에 대해 매우 엄격하다.<br/>
또한 `FETCH JOIN`과 `GROUP BY`를 함께 사용하는 것도 JPA에서는 매우 제한적이기 때문에 정렬 쿼리를 작성하는 데 큰 어려움이 있었다.

<br/>

### 문제 해결 (@Fomula)

이때 `@Fomula`를 알게 되었다.<br/>
`@Formula`는 JPA의 명세는 아니지만 Hiberante에서 제공하는 어노테이션이다. 이를 사용하면 가상 컬럼을 매핑할 수 있다. 가상컬럼이라는 것은 JPA 상에는 존재하지만 DB에는 생성되지 않는 칼럼을 말한다. 이때 주의해야 할 점은 JPQL이 아닌 네이티브 SQL을 사용해야 한다는 점이다.

```java
@Data
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Builder
@Entity
@Table(name = "COMMENTS")
public class Comment {
	@Id
	@GeneratedValue(generator = "seq_comments_id")
	@SequenceGenerator(name = "seq_comments_id", sequenceName = "SEQ_COMMENTS_ID", allocationSize = 1)
	private int id;
	private Date postdate;
	private String content;
	private String tablename;
	private int recodenum;
	
	// private String user_id;
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "USER_ID")
	private User user;
	
	// private int comm_id;
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "COMM_ID")
	private Comment comment;

	@OneToMany(mappedBy = "comment", cascade = CascadeType.ALL)
	private List<Comment> subcomment = new ArrayList<Comment>();
	
	@Formula("(SELECT COUNT(*) FROM likes l WHERE l.recodenum = id AND l.tablename = 'comments')")
	private int likecount;
}
```

위와 같이 Comment 엔티티에 `@Fomula`를 사용하여 가상 컬럼인 `likecount`를 정의해주었다. 이 필드는 DB에 존재하지 않지만 조회 시 해당 서브쿼리가 실행되어 `likecount` 값을 계산한다. JPA에서는 이 값을 마치 일반 필드처럼 사용할 수 있다. 단, 읽기 전용 필드이며 `INSERT` 또는 `UPDATE` 대상이 아니다.

```java
public interface CommentRepository extends JpaRepository<Comment, Integer> {
	@Query("SELECT c FROM Comment c " +
		       "LEFT JOIN FETCH c.user u " +
		       "LEFT JOIN FETCH c.comment " +
		       "WHERE c.tablename = :tablename AND c.recodenum = :recodenum " +
		       "ORDER BY c.likecount DESC, c.id ASC")
	List<Comment> findAllByTablenameAndRecodenumOrderByLikecount(
	    @Param("tablename") String tablename,
	    @Param("recodenum") int recodenum);
}
```

그리고 JPA의 `@Query`를 통해 쿼리를 생성하는데 이때 `c.likecount`를 기준으로 정렬한다. `c.likecount`는 JPA 상에 존재하는 comment의 컬럼이기 때문에 정상적으로 동작한다.












