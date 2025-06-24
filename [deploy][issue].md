쩝쩝박사 목록
pageable

로그를 확인해봄


```
tail -n 100 catalina.out
```





```
ORA-00933: SQL command not properly ended
```

오류 의미
Oracle DB의 ORA-00933 오류는 다음과 같은 의미입니다:

"SQL 명령문이 올바르게 종료되지 않았습니다."

즉, 작성한 JPQL 또는 SQL이 문법적으로 잘못되었거나, Oracle에서 허용하지 않는 형식이라는 뜻입니다.















JPQL/SQL 문법 오류
--

예: ORDER BY 뒤에 LIMIT 사용


Oracle은 LIMIT을 지원하지 않음 → ROWNUM 또는 OFFSET/FETCH 사용해야









가장 유력한 지점
이 코드에서 발생했을 가능성이 큽니다:

java
복사
편집
chompRepository.findByCategory(category, pageable);
Oracle에서 Pageable 적용 시 생성되는 SQL이 다음처럼 잘못될 수 있습니다:

sql
복사
편집
SELECT ... FROM CHOMP WHERE CATEGORY = ? ORDER BY ... LIMIT 10 OFFSET 0  -- ❌ Oracle에서 LIMIT 문법 오류



방법 1. JPQL 사용 시 Pageable이 Oracle과 충돌하는 경우
Oracle은 LIMIT이 아니라 ROWNUM 또는 OFFSET ... FETCH NEXT ... 구문을 사용해야 합니다.

→ 해결하려면 Spring Data JPA가 Oracle에 맞게 변환하도록 설정하거나, native query를 Oracle 문법에 맞게 작성해야 합니다.

방법 2. findByCategory 메서드가 내부적으로 문제를 일으키는 경우
👉 임시 해결 (디버깅 목적):
java
복사
편집
if ("all".equals(category)) {
    chompPage = chompRepository.findAll(pageable);
} else {
    List<Chomp> list = chompRepository.findByCategory(category);
    int start = (int) pageable.getOffset();
    int end = Math.min((start + pageable.getPageSize()), list.size());
    List<Chomp> pageList = list.subList(start, end);
    chompPage = new PageImpl<>(pageList, pageable, list.size());
}
✔ 이 방법은 DB 쿼리에서 페이징하지 않고, 메모리에서 페이징하는 임시 방안입니다. 성능 이슈가 있을 수 있으므로, 정확한 native query 또는 JPQL 수정이 필요합니다.

```
@Repository
public interface ChompRepository extends JpaRepository<Chomp, Integer> {
	Page<Chomp> findAll(Pageable pageable);
	Page<Chomp> findByCategory(String category, Pageable pageable);
}








🔥 발생하는 이유
Oracle은 **MySQL이나 PostgreSQL처럼 LIMIT/OFFSET**을 지원하지 않기 때문에, Spring Data가 생성하는 SQL이 아래와 같을 경우:

sql
복사
편집
SELECT * FROM chomp WHERE category = ? ORDER BY id LIMIT 10 OFFSET 0;  -- ❌ Oracle 문법 오류
Oracle에서는 LIMIT 대신 다음처럼 작성해야 합니다:

sql
복사
편집
SELECT * FROM chomp WHERE category = ? ORDER BY id OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;  -- ✅ Oracle 12c+





결 방법
방법 1. @Query + Oracle 문법 직접 작성 (추천)
java
복사
편집
@Query(
  value = "SELECT * FROM CHOMP WHERE CATEGORY = :category ORDER BY ID OFFSET :offset ROWS FETCH NEXT :size ROWS ONLY",
  countQuery = "SELECT COUNT(*) FROM CHOMP WHERE CATEGORY = :category",
  nativeQuery = true
)
Page<Chomp> findByCategoryNative(@Param("category") String category,
                                 @Param("offset") int offset,
                                 @Param("size") int size);
그리고 서비스에서는 이렇게 호출해야 합니다:

java
복사
편집
int offset = (int) pageable.getOffset();
int size = pageable.getPageSize();
Page<Chomp> chompPage = chompRepository.findByCategoryNative(category, offset, size);



<h2 data-start="129" data-end="153">1. <strong data-start="137" data-end="153">Oracle 버전 차이</strong></h2>
<ul data-start="154" data-end="214">
<li data-start="154" data-end="214">
<p data-start="156" data-end="214">로컬과 배포 환경의 Oracle 버전이 다를 경우, SQL 구문 지원이 달라 문제가 발생할 수 있습니다.</p>
</li>
</ul>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
예시 | 설명
-- | --
로컬: Oracle 19c | OFFSET ... FETCH 지원
서버: Oracle 11g 이하 | OFFSET, FETCH 미지원 → ORA-00933 발생

</div></div>





 해결 전략 (Oracle 11g 호환용 페이징 처리)
🔧 방법 1. nativeQuery + Oracle 11g 방식 (ROWNUM) 직접 사용 – 가장 안전하고 추천
ROWNUM 기반 페이징 쿼리를 사용해야 합니다.

📌 Repository 수정:
java
복사
편집
@Query(
  value = "SELECT * FROM ( " +
          "  SELECT inner_query.*, ROWNUM AS rn FROM ( " +
          "    SELECT * FROM CHOMP WHERE CATEGORY = :category ORDER BY ID DESC " +
          "  ) inner_query WHERE ROWNUM <= :endRow " +
          ") WHERE rn > :startRow",
  countQuery = "SELECT COUNT(*) FROM CHOMP WHERE CATEGORY = :category",
  nativeQuery = true
)
Page<Chomp> findByCategoryOracle11g(@Param("category") String category,
                                    @Param("startRow") int startRow,
                                    @Param("endRow") int endRow);
📌 Service에서 호출 예시:
java
복사
편집
int startRow = page * size;
int endRow = startRow + size;

Page<Chomp> chompPage = chompRepository.findByCategoryOracle11g(category, startRow, endRow);
⚠️ Pageable을 직접 넘기지 않고, startRow/endRow로 계산해야 합니다.

🔧 방법 2. JPA 기본 메서드 대신 수동 페이징 (데이터 적을 경우만)
java
복사
편집
List<Chomp> all = chompRepository.findByCategory(category); // 페이징 없이 전체
int start = (int) pageable.getOffset();
int end = Math.min(start + pageable.getPageSize(), all.size());

List<Chomp> content = all.subList(start, end);
Page<Chomp> pageResult = new PageImpl<>(content, pageable, all.size());
⚠️ 데이터가 많으면 성능에 큰 영향을 주므로 테스트/임시용으로만 사용하세요.

✨ 참고: LIMIT이나 OFFSET 있는 nativeQuery는 무조건 Oracle 12c 이상에서만 가능
sql
복사
편집
-- ❌ Oracle 11g 이하에서는 오류
SELECT * FROM CHOMP OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;







<h2 data-start="111" data-end="142">1. 우회 (ROWNUM 방식) 계속 쓰는 경우</h2>
<h3 data-start="144" data-end="159">📌 언제 적합한가?</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
상황 | 설명
-- | --
✅ 현재 서버에 Oracle 11g밖에 설치할 수 없음 | 사내 정책, 라이선스, 운영 환경 제한 등
✅ DB와 연동된 시스템이 많아 업그레이드가 리스크 큼 | 예: ERP, 레거시 시스템
✅ 개발이 거의 완료됐고 페이징 로직은 몇 개 안 됨 | 예: 조회만 2~3개 정도
✅ 단기 프로젝트 / 일회성 앱 | 유지보수보다는 당장 완성도가 중요

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<h3 data-start="877" data-end="885">✅ 장점</h3>
<ul data-start="886" data-end="1040">
<li data-start="886" data-end="926">
<p data-start="888" data-end="926"><code data-start="888" data-end="898">Pageable</code>을 <strong data-start="900" data-end="926">JPA 기본 방식으로 그대로 쓸 수 있음</strong></p>
</li>
<li data-start="927" data-end="964">
<p data-start="929" data-end="964">Hibernate 자동 쿼리가 Oracle 문법과 충돌하지 않음</p>
</li>
<li data-start="965" data-end="1020">
<p data-start="967" data-end="1020">추후 <code data-start="970" data-end="978">OFFSET</code>, <code data-start="980" data-end="987">FETCH</code>, <code data-start="989" data-end="1001">JOIN FETCH</code>, <code data-start="1003" data-end="1012">LIMIT 1</code> 등 사용 가능</p>
</li>
<li data-start="1021" data-end="1040">
<p data-start="1023" data-end="1040">코드 간결, 표준화, 생산성 ↑</p>
</li>
</ul>
<h3 data-start="1042" data-end="1050">❌ 단점</h3>
<ul data-start="1051" data-end="1127">
<li data-start="1051" data-end="1083">
<p data-start="1053" data-end="1083">Oracle 설치/마이그레이션 작업 필요 (시간/노력)</p>
</li>
<li data-start="1084" data-end="1106">
<p data-start="1086" data-end="1106">테스트/운영 전환 시 신중히 해야 함</p>
</li>
<li data-start="1107" data-end="1127">
<p data-start="1109" data-end="1127">EC2 리소스 부족하면 실패 가능</p></li></ul>

이런 이유로 결국 oracle 18c 설치
장기적으로 서비스 확장하거나 팀이 유지보수한다면 Oracle 업그레이드가 압도적으로 낫습니다.
단기/소규모 프로젝트에서는 우회로 빠르게 대응하고, 필요 시 나중에 업그레이드하는 것도 방법입니다.














