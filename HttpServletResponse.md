# 역할
- HTTP 응답 메시지 생성
  - HTTP 응답코드 지정
  - 헤더 생성
  - 바디 생성
- 편의 기능 제공
  - Content-Type, 쿠키, Redirect

<br>

# 기본 사용법
```java
// [status-line]
response.setStatus(HttpServletResponse.SC_OK); // 200

// [response-headers]
response.setHeader("Content-Type", "text/plain;charset=utf8");
response.setHeader("Cache-Control", "no-cache, no-store, must-revalidate");
response.setHeader("Pragma", "no-cache");
response.setHeader("my-header", "hello");

// [Content 편의 메서드]
// response.setHeader("Content-Type", "text/plain;charset=utf8");
response.setContentType("text/plain");
response.setCharacterEncoding("utf-8");
response.setContentLength(2); // 생략시 자동 생성됨

// [쿠키 편의 메서드]
// response.setHeader("Set-Cookie", "myCookie=good; Max-Age=600");
Cookie cookie = new Cookie("myCookie", "good");
cookie.setMaxAge(600); // 600초
response.addCookie(cookie);

// [redirect 편의 메서드]
//response.setStatus(HttpServletResponse.SC_FOUND); // 302
//response.setHeader("Location", "/basic/hello-form.html");
response.sendRedirect("/basic/hello-form.html");
```
- `setHeader()` 를 통해 헤더 이름과 값을 일일이 적어도 되지만 해당 헤더들을 지원하는 메서드가 있음