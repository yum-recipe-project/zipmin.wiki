### 문서 이력 관리

<div style="overflow-x: auto; white-space: nowrap;">

<table style="min-width:1500px; border-collapse: collapse;">
  <tr>
    <th>기능 ID</th>
    <th>기능명</th>
    <th>설명</th>
    <th>입력</th>
    <th>출력</th>
    <th>예외</th>
    <th>비고</th>
  </tr>
  <tr>
    <td>USER-03-02</td>
    <td>비밀번호 재설정</td>
    <td align="left">사용자가 이메일을 통해 비밀번호를 재설정하는 기능</td>
    <td>email, token, newPassword</td>
    <td>200 OK</td>
    <td>TOKEN_EXPIRED</td>
    <td>-</td>
  </tr>
</table>

</div>


<div style="overflow-x: auto; white-space: nowrap;">
<table>
  <tr>
    <th>단계</th>
    <th>주체</th>
    <th>입력</th>
    <th>처리 내용</th>
    <th>출력</th>
    <th>비고</th>
<th>입력</th>
    <th>처리 내용</th>
    <th>출력</th>
    <th>비고</th>
  </tr>
  <tr>
    <td>1</td>
    <td>USER</td>
    <td>email</td>
    <td>재설정 요청 API 호출</td>
    <td>200 OK</td>
    <td>추가</td>
  </tr>
</table>
</div>





<br/>

### 기능 정의서

<div style="overflow-x: auto; white-space: nowrap;">

| 기능 코드 | 대분류 | 소분류 | 기능명 | 기능 상세 | 수집 정보 | 유효성 처리 | 예외 조건 | 예외 처리 | 백엔드 처리 | 프론트엔드 처리 |
|:----:|:----:|:----:|:----:|------|------|------|------|------|------|------|
| USER-001-001 | 회원 | 로그인 | 일반 로그인 | 사용자가 아이디와 비밀번호를 입력하여 직접 로그인함 | 아이디, 비밀번호 | 아이디 누락 시 안내<br/>비밀번호 누락 시 안내 | 아이디와 비밀번호 불일치 | 

</div>
