## CLASSPATH 설정

```
vi .bash_profile
```

파일의 맨 아래에 다음을 추가합니다.

```
#JDBC Settings
CLASSPATH=/u01/app/oracle/product/11.2.0/xe/jdbc/lib/ojdbc6.jar:.;
export CLASSPATH;
```

변경 사항을 즉시 반영합니다.

```
source ~/.bash_profile
```

정상적으로 적용되었는지를 확인합니다.

```
javap oracle.jdbc.driver.OracleDriver
```

<br/><br/><br/>

## 테스트 테이블 생성 (SQL)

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

### Tomcat JDBC 연동 설정

JDBC 드라이버를 톰캣 lib 폴더에 복사합니다.

```
cp /opt/oracle/product/18c/dbhomeXE/jdbc/lib/ojdbc8.jar ~/apache-tomcat-10.XXX/lib/
```

톰캣을 재실행합니다.

```
cd apache-tomcat-10.XXX/bin
```

```
./shutdown.sh
```

```
./startup.sh
```

<br/><br/><br/>

## 4. JSP 테스트 페이지 작성

톰캣 webapps/ROOT에 JdbcConnect.jsp 파일을 만들어서 테스트해본다.

```
cd apache-tomcat-10.1.42/webapps/ROOT
```

```
vi JdbcConnect.jsp
```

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