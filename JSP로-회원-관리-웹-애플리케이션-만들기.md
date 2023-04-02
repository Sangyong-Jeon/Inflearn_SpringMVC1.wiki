# JSP 라이브러리 추가

JPS를 사용하려면 라이브러리가 필요하다.

- 스프링 부트 3.0 미만
```java
implementation 'org.apache.tomcat.embed:tomcat-embed-jasper'
implementation 'javax.servlet:jstl'
```

- 스프링 부트 3.0 이상
```java
implementation 'org.apache.tomcat.embed:tomcat-embed-jasper'
implementation 'jakarta.servlet:jakarta.servlet-api'
implementation 'jakarta.servlet.jsp.jstl:jakarta.servlet.jsp.jstl-api'
implementation 'org.glassfish.web:jakarta.servlet.jsp.jstl'
```

# 회원 등록 폼 JSP

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Title</title>
</head>
<body>
<form action="/jsp/members/save.jsp" method="post">
    username: <input type="text" name="username"/>
    age: <input type="text" name="age"/>
    <button type="submit">전송</button>
</form>
</body>
</html>
```

- 첫 줄은 JSP 문서라는 의미로써, JSP 문서는 이렇게 시작해야 함
- 회원 등록 폼 JSP는 첫 줄을 제외하고는 HTML과 동일함
- JSP는 서버 내부에서 서블릿으로 변환됨
  - 이전에 만들었던 MemberFormServlet과 비슷한 모습으로 변환됨

# 회원 저장 JSP

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="hello.servlet.domain.member.Member" %>
<%@ page import="hello.servlet.domain.member.MemberRepository" %>
<%
    //request, response 사용 가능
    MemberRepository memberRepository = MemberRepository.getInstance();

    System.out.println("MemberSaveServlet.service");
    String username = request.getParameter("username");
    int age = Integer.parseInt(request.getParameter("age"));

    Member member = new Member(username, age);
    memberRepository.save(member);
%>
<html>
<head>
    <title>Title</title>
</head>
<body>
성공
<ul>
    <li>id=<%=member.getId()%></li>
    <li>username=<%=member.getUsername()%></li>
    <li>age=<%=member.getAge()%></li>
</ul>
<a href="/index.html">메인</a>
</body>
</html>
```
- JSP는 자바 코드 사용 가능
- `<%@ page import="hello.servlet.domain.member.Member" %>`는 자바의 import문과 같음
- `<% ~~ %>` 이 부분에는 자바 코드 입력 가능
- `<%= ~~ %>` 이 부분에는 자바 코드 출력 가능
- 회원 저장 서블릿 코드와 같아보이지만 다른점이 있다면 JSP는 HTML 중심으로 자바 코드를 부분 입력하고 HTML 중간에 자바 코드를 출력함

# 회원 목록 JSP
```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="hello.servlet.domain.member.MemberRepository" %>
<%@ page import="hello.servlet.domain.member.Member" %>
<%@ page import="java.util.List" %>
<%
    MemberRepository memberRepository = MemberRepository.getInstance();
    List<Member> members = memberRepository.findAll();
%>
<html>
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<a href="/index.html">메인</a>
<table>
    <thead>
    <th>id</th>
    <th>username</th>
    <th>age</th>
    </thead>
    <tbody>
    <%
        for (Member member : members) {
            out.write("     <tr>");
            out.write("         <td>" + member.getId() + "</td>");
            out.write("         <td>" + member.getUsername() + "</td>");
            out.write("         <td>" + member.getAge() + "</td>");
            out.write("     </tr>");
        }
    %>
    </tbody>
</table>

</body>
</html>
```
- 회원 리포지토리에서 모든 회원 조회해서 중간에 `<tr><td>` HTML 태그 반복해서 출력함
- `out`은 JSP 내에서 선언하지 않고 사용할 수 있는 JSP 기본객체(내장객체)
  - `out` : JSP 페이지가 생성하는 결과를 출력할 때 사용되는 출력 스트림
  - JSP 페이지가 생성하는 모든 내용은 out 기본객체를 통해서 전송됨

# 서블릿과 JSP의 한계

- 서블릿으로 개발할 때는 뷰(View)화면을 위한 HTML 만드는 작업이 자바 코드에 섞여서 복잡하고 어려움
- JPS를 사용한 덕부네 뷰를 생성하는 HTML 작업을 깔끔하게 가져감
  - 또한 중간중간 동적 변경이 필요한 부분에만 자바 코드 적용
- 회원 저장 JSP를 보면 코드 상위 절반은 회원을 저장하기 위한 비즈니스 로직이고, 나머지 하위는 결과를 HTML로 보여주기 위한 뷰 영역
  - 회원 목록도 마찬가지이며, JPS에 다양한 코드가 있음
  - 즉, JSP는 많은 역할을 하므로 유지보수하기 힘듬

위 단점 때문에 MVC 패턴이 등장함
- 비즈니스 로직은 서블릿처럼 다른 곳에서 처리
- JSP는 목적에 맞게 HTML로 화면(View)을 그리는 일에 집중