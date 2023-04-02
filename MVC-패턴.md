# MVC 패턴 개요

### 너무 많은 역할
- 하나의 서블릿 or JSP만으로 비즈니스 로직과 뷰 렌더링까지 모두 처리하면 너무 많은 역할로 유지보수하기 힘듬

### 변경의 라이프 사이클
- 비즈니스 로직과 뷰는 변경의 라이프 사이클이 다름
- 비즈니스 로직과 뷰는 수정하는 일이 각각 다르게 발생할 가능성이 높고, 서로에게 영향 X

### 기능 특화
- JSP 같은 뷰 템플릿은 화면을 렌더링 하는데 최적화되어 있음
- 화면 렌더링의 업무만 담당하는 것이 가장 효과적

### Model, View, Controller
- 하나의 서블릿이나, JSP로 처리하던 것을 Controller와 View 영역으로 서로 역할을 나눈 것을 말함
- 웹 애플리케이션은 보통 MVC 패턴 사용
- Controller
  - HTTP 요청을 받아서 파라미터 검증하고 비즈니스 로직 실행
  - 뷰에 전달할 결과 데이터를 조회해서 모델에 담음
- Model
  - View에 출력할 데이터를 담아둠
  - View가 필요한 데이터를 모두 Model에 담아서 전달해주는 덕분에 View는 비즈니스 로직이나 데이터 접근을 몰라도 되고, 화면을 렌더링 하는 일에 집중할 수 있음
- View
  - Model에 담겨있는 데이터를 사용해서 화면을 그림
  - HTML을 생성하는 부분을 말함

> 컨트롤러에 비즈니스 로직을 둘 수는 있지만, 이러면 너무 많은 역할을 담당하게 됨. 그래서 일반적으로 Service라는 계층을 별도로 만들어서 비즈니스 로직 처리함.

### MVC 패턴 이전
<img width="635" alt="image" src="https://user-images.githubusercontent.com/80039556/229339977-f66242d0-ebd3-410b-96b9-c1df5cb205f5.png">

### MVC 패턴 이후
<img width="649" alt="image" src="https://user-images.githubusercontent.com/80039556/229339985-910d66d2-7b8e-4660-bb56-a59abd65d312.png">

# MVC 패턴 적용하기

- 서블릿을 컨트롤러로 사용하고, JSP를 뷰로 사용해서 MVC 패턴 적용해보기
- Model은 HttpServletRequest 객체 사용
- request는 내부에 데이터 저장소를 가지고 있음

### 회원 등록 폼 - 컨트롤러
```java
@WebServlet(name = "mvcMemberFormServlet", urlPatterns = "/servlet-mvc/members/new-form")
public class MvcMemberFormServlet extends HttpServlet {

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String viewPath = "/WEB-INF/views/new-form.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);// 컨트롤러에서 뷰로 이동할 때 사용하는 거
        dispatcher.forward(request, response);

    }
}
```
- `dispatcher.forward()` : 다른 서블릿 or JSP로 이동할 수 있는 기능으로, 서버 내부에서 다시 호출이 발생함
- `/WEB-INF` 경로에 JSP 파일이 있어서 `viewPath`로 적어줌

### redirect vs forward

redirect 는 실제 클라이언트(웹 브라우저)에 응답이 나갔다가 클라이언트가 redirect 경로로 다시 요청함.

따라서 클라이언트가 인지하고 URL도 실제로 변경됨.

forward는 내부에서 일어나는 호출이므로 클라이언트가 인지하지 못함.

### 회원 등록 폼 - 뷰
```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Title</title>
</head>
<body>

<!-- 상대경로 사용, [현재 URL이 속한 계층 경로 + /save] -->
<form action="save" method="post">
    username: <input type="text" name="username"/>
    age: <input type="text" name="age"/>
    <button type="submit">전송</button>
</form>

</body>
</html>
```

- `main/webapp/WEB-INF/views/new-form.jsp`
- form의 action을 보면 절대 경로("/"로 시작)가 아니라 상대경로("/" 포함X)이다
  - 상대경로 사용 시, 현재 URL이 속한 계층 경로 + save 호출됨
  - 현재 계층 경로 : `/servlet-mvc/members/`
  - 결과 : `/servlet-mvc/members/save`

### 회원 저장 - 컨트롤러

```java
@WebServlet(name = "mvcMemberSaveServlet", urlPatterns = "/servlet-mvc/members/save")
public class MvcMemberSaveServlet extends HttpServlet {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        //Model에 데이터를 보관한다.
        request.setAttribute("member", member);

        String viewPath = "/WEB-INF/views/save-result.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```
- HttpServletRequest를 Model로 사용

### 회원 저장 - 뷰
```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Title</title>
</head>
<body>
성공
<ul>
    <li>id=${member.id}</li>
    <li>username=${member.username}</li>
    <li>age=${member.age}</li>
</ul>
<a href="/index.html">메인</a>
</body>
</html>
```
- `<%= ~~ %>` 문법으로 모델에 저장한 member 객체를 꺼낼 수 있지만 복잡해짐
- JSP는 `${}` 문법을 제공하기에 이걸 사용해서 request의 attribute에 담긴 데이터를 조회

### 회원 목록 조회 - 컨트롤러
```java
@WebServlet(name = "mvcMemberListServlet", urlPatterns = "/servlet-mvc/members")
public class MvcMemberListServlet extends HttpServlet {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        List<Member> members = memberRepository.findAll();

        request.setAttribute("members", members);

        String viewPath = "/WEB-INF/views/members.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```

### 회원 목록 조회 - 뷰
```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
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
    <c:forEach var="item" items="${members}">
        <tr>
            <td>${item.id}</td>
            <td>${item.username}</td>
            <td>${item.age}</td>
        </tr>
    </c:forEach>
    </tbody>
</table>
</body>
</html>
```
- 모델에 담아둔 members를 JSP가 제공하는 taglib 기능을 사용해서 반복 출력함
- `<c:forEach>` 를 사용하려면 2번째 줄처럼 선언해야함
- 위 기능을 사용안하면 이전에 배웠던 대로 for 루프 돌려야하므로 지저분해짐

# MVC 패턴 한계

- MVC 패턴을 적용하여 컨트롤러의 역할과 뷰를 렌더링하는 역할을 명확하게 구분함
- 뷰는 화면 렌더링 역할만 하므로 코드가 깔끔하고 직관적임
  - 단순하게 모델에서 필요한 데이터만 꺼내고 화면 생성함
- 컨트롤러는 중복이 많음

### MVC 컨트롤러 단점
- 포워드 중복
  - View로 이동하는 코드가 항상 중복 호출됨
```java
RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
dispatcher.forward(request, response);
```

- ViewPath 중복
  - prefix : `/WEB-INF/views/`
  - suffix : `.jsp`
- JSP가 아닌 thymeleaf 같은 다른 뷰 변경 시 전체 코드 변경해야 함

- 사용하지 않는 코드
  - `HttpServletRequest`, `HttpServletResponse` 를 사용하지 않을 때도 있음

- 공통 처리 어려움
  - 컨트롤러에서 공통 처리해야하는 부분이 생기면 복잡해짐
  - 따라서 프론트 컨트롤러(Front Controller) 패턴 필요함

> 위 한계를 극복한 스프링 MVC의 핵심은 프론트 컨트롤러이다



MVC 덕분에 컨트롤러 로직과 뷰 로직을 확실하게 분리한 것을 확인할 수 있음.
향후 화면 수정 시 뷰 로직만 변경하면 됨.