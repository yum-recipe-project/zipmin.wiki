## 1. CLASSPATH 설정

```
vi .bash_profile
```

파일의 맨 아래에 다음을 추가합니다.

```
#JDBC Settings
CLASSPATH=/opt/oracle/product/18c/dbhomeXE/jdbc/lib/ojdbc8.jar:.;
export CLASSPATH;
```

변경 사항을 즉시 반영합니다.

```
source .bash_profile
```

정상적으로 적용되었는지를 확인합니다.

```
javap oracle.jdbc.driver.OracleDriver
```

<img src="https://github.com/user-attachments/assets/9f5c4ca2-9236-4e87-9163-35275020083e" />

<img src="https://github.com/user-attachments/assets/b43629c0-a0db-4616-ad50-95b518be2e03" />

<br/><br/><br/><br/>

## 2. 테스트 테이블 생성 (SQL)

```
sqlplus zipmin/패스워드
```

```sql
CREATE TABLE tb (
  idx NUMBER PRIMARY KEY,
  name VARCHAR2(50) NOT NULL
);

INSERT INTO tb VALUES (1, 'Lee');
INSERT INTO tb VALUES (2, 'Kim');
INSERT INTO tb VALUES (3, 'Sung');
INSERT INTO tb VALUES (4, 'Ryu');

COMMIT;
```

<br/><br/><br/>

### 3. Tomcat JDBC 연동 설정

JDBC 드라이버를 톰캣 lib 폴더에 복사합니다.

```
cd apache-tomcat-10.1.42/lib
```

```
cp /opt/oracle/product/18c/dbhomeXE/jdbc/lib/ojdbc8.jar .
```

<img src="https://github.com/user-attachments/assets/802ad03b-b3ab-4bc7-b3b2-de6518760e95" />

<br/>

톰캣을 재실행합니다.

```
cd
```

```
cd apache-tomcat-10.1.42/bin
```

```
./shutdown.sh
```

```
./startup.sh
```

<img src="https://github.com/user-attachments/assets/5f770489-2bf3-4ff6-9b66-bf51f7cf426b" />

<br/><br/><br/><br/>

## 4. JSP 테스트 페이지 작성

톰캣 webapps/ROOT에 JdbcConnect.jsp 파일을 만들어서 테스트해본다.

```
cd
```

```
cd apache-tomcat-10.1.42/webapps/ROOT
```

```
vi JdbcConnect.jsp
```

<img src="https://github.com/user-attachments/assets/d58d98a8-b63e-420d-8a7d-8d53487bdc2f" />

<br/>

아래 코드의 패스워드를 수정해서 작성해야한다.

```jsp
<%@ page language="java"
    import="java.sql.*"
    contentType="text/html;charset=UTF-8" %>
<html>
<head><title>JDBC 테스트</title></head>
<body>
<h2>tb 테이블 목록</h2>
<%
Class.forName("oracle.jdbc.driver.OracleDriver");
Connection con =
    DriverManager.getConnection("jdbc:oracle:thin:@127.0.0.1:1521:xe","zipmin", 패스워드);
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery("select * from tb");
while(rs.next()){
    out.println("row = "+rs.getString("idx") + " : " + rs.getString("name") +"<br>");
}
rs.close();
stmt.close();
con.close();
%>
<body>
</html>
```

브라우저에서 `http://<EC2-PUBLIC-IP>:<PORT>/JdbcConnect.jsp` 접속 시 데이터가 정상 출력되면 성공입니다.

<img src="https://github.com/user-attachments/assets/c734debc-95dd-4641-a8f6-8e06d2385e67" />
