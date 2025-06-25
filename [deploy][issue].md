### 문제 상황

쩝쩝박사 목록 페이지에서 카테고리별로 게시글을 페이징 처리하려 했지만 배포 후 페이지가 출력되지 않는 현상이 발생했습니다.<br/>
배포 환경은 OpenJDK 17 / Tomcat 10.1 / Oracle 11g 였습니다.

API가 정상적으로 불러와지지 않은 것으로 판단되어 로그를 확인해보았습니다.

<br/><br/>

### 로그 확인

```
cd
```

```
cd apache-tomcat-10.1.31/logs/
```

```
cat catalina.out
```

로그 하단에서 다음과 같은 에러를 발견했습니다.

```
ORA-00933: SQL command not properly ended
```

SQL 명령문이 올바르게 종료되지 않았다는 이 요류는 작성한 JPQL 또는 SQL이 문법적으로 잘못되었거나 Oracle에서 허용하지 않는 형식이라는 의미입니다.

<br/><br/>

### 원인 분석

```java
@Repository
public interface ChompRepository extends JpaRepository<Chomp, Integer> {
    Page<Chomp> findByCategory(String category, Pageable pageable);
}
```

```java
chompRepository.findByCategory(category, pageable);
```

Spring Data JPA에서 Pageable을 사용할 경우 내부적으로 다음과 같은 SQL이 생상됩니다.

```sql
SELECT * FROM CHOMP WHERE CATEGORY = ? ORDER BY ID LIMIT 10 OFFSET 0;
```

이 쿼리는 MySQL이나 PostgreSQL에서는 정상적으로 작동하지만 **Oracle 11g에서는 LIMIT, OFFSET을 지원하지 않아 오류가 발생**합니다.

<br/><br/>

### 해결 방법 1 : nativeQuery + Oracle 11g 전용 ROWNUM 방식

Oracle 11g에서도 페이징이 가능하고 실제 DB 쿼리 기반으로 성능 확보가 가능하다는 장점이 있지만 Pageable 객체를 직접 넘기지 못하고 수동 계산이 필요하다는 단점이 있습니다.

```java
@Query(
  value = "SELECT * FROM ( " +
          "  SELECT inner_query.*, ROWNUM AS rn FROM ( " +
          "    SELECT * FROM CHOMP WHERE CATEGORY = :category ORDER BY ID DESC " +
          "  ) inner_query WHERE ROWNUM <= :endRow " +
          ") WHERE rn > :startRow",
  countQuery = "SELECT COUNT(*) FROM CHOMP WHERE CATEGORY = :category",
  nativeQuery = true
)
Page<Chomp> findByCategory(@Param("category") String category,
                                    @Param("startRow") int startRow,
                                    @Param("endRow") int endRow);
```

```java
int startRow = page * size;
int endRow = startRow + size;

Page<Chomp> chompPage = chompRepository.findByCategory(category, startRow, endRow);
```

<br/><br/>

### 해결 방법 2 : 메모리 기반 수동 페이징

이 방법은 DB 쿼리에서 페이징하지 않고, 메모리에서 페이징하는 임시 방안입니다. 성능 이슈가 있을 수 있으므로 정확한 native query 또는 JPQL 수정이 필요합니다.

빠르게 테스트 가능하고 복잡한 native query 없이 로직이 구현이 가능하나 모든 데이터를 메모리에 올리므로 성능 저하가 우려됩니다. 따라서 대량 데이터 환경에서는 사용 불가합니다.

```java
List<Chomp> all = chompRepository.findByCategory(category); // 전체 조회

int start = (int) pageable.getOffset();
int end = Math.min(start + pageable.getPageSize(), all.size());

List<Chomp> pageList = all.subList(start, end);
Page<Chomp> chompPage = new PageImpl<>(pageList, pageable, all.size());
```

<br/><br/>

### 해결 방법 3 : Oracle 업그레이드 (11g → 18c)

Oracle 12c 이상부터는 `OFFSET ... FETCH NEXT` 문법을 지원하므로 Spring Data JPA의 Pageable과 호환됩니다.

<br/><br/>

### 최종 결정 : Oracle 18c로 업그레이드

해당 해결 방법으로 결정한 이유는 다음과 같습니다.

| 상황 | 설명 |
|-------|-------|
| 기존 Oracle 11g | LIMIT/OFFSET 미지원으로 JPA Pageable 작동 불가 |
| 프로젝트 구조 | 대부분의 조회 APId에서 Pageable 사용 |
| 코드 표준화 | native query 없이 JPA 기본 기능 사용 선호 |
| 유지보수 | 유지보수하기 쉽게 설계 필요 |
| 성능 고려 | 메모리 페이징 방식은 확장성에 불리함 |

<br/><br/>

### 결과

* ORA-00933 오류는 Oracle 11g의 SQL 문법 제약으로 인해 발생한 문제
* 장기적인 유지보수성과 성능, 표준화 측면에서 Oracle 18c로 업그레이드하는 것이 최선
* 결과적으로 쩝쩝박사 목록의 페이징 기능을 포함한 전반적인 API 안정성 확보
