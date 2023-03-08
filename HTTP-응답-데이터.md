# 단순 텍스트 응답

```java
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    PrintWriter writer = response.getWriter();
    writer.println("단순텍스트 응답");
}
```

<br>

# HTML 응답
```java
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    //Content-Type: text/html;charset=utf-8
    response.setContentType("text/html");
    response.setCharacterEncoding("utf-8");

    PrintWriter writer = response.getWriter();
    writer.println("<html>");
    writer.println("<body>");
    writer.println("  <div>안녕?</div>");
    writer.println("</body>");
    writer.println("</html>");
}
```
- HTTP 응답으로 HTML을 반환할 때는 content-type을 `text/html`로 지정해야 함

<br>

# API JSON
```java
//Content-Type: application/json
response.setHeader("content-type", "application/json");
response.setCharacterEncoding("utf-8");

HelloData data = new HelloData();
data.setUsername("hello");
data.setAge(20);

ObjectMapper objectMapper = new ObjectMapper();
//{"username":"hello","age":20}
String result = objectMapper.writeValueAsString(data);
response.getWriter().write(result);
```
- HTTP 응답으로 JSON 반환할 때는 content-type을 `application/json`으로 지정해야 함
- Jackson 라이브러리가 제공하는 `writeValueAsString()`을 사용하면 객체를 json 문자로 변경 가능
- `application/json`은 스펙상 utf-8을 사용하도록 지정되어 있음
  - 따라서 charset=utf-8과 같은 추가 파라미터를 지원하지 않음
  - `application/json;charset=utf-8`이라고 안적어도 됨