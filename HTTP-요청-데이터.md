HTTP 요청 메시지를 통해 클라이언트에서 서버로 데이터 전달하는 대표적인 3가지 방법
- GET - 쿼리 파라미터
  - `/url?username=hello&age=20`
  - 메시지 바디 없이 URL의 쿼리 파라미터에 데이터를 포함해서 전달
  - e.g. 검색, 필터, 페이징 등에서 많이 사용되는 방식
- POST - HTML From
  - `content-type : application/x-www-form-urlencoded`
  - 메시지 바디에 쿼리 파라미터 형식으로 전달 : `username=hello&age=20`
  - e.g. 회원 가입, 상품 주문, HTML Form 사용
- HTTP message body에 데이터를 직접 담아서 요청
  - HTTP API에서 주로 사용
  - JSON, XML, TEXT
  - 데이터 형식은 주로 JSON 사용함
  - POST, PUT, PATCH

<br>

# GET 쿼리 파라미터
- 전달 데이터
  - username=hello
  - age=20

쿼리 파라미터는 URL에 다음과 같이 `?` 를 시작으로 보내며, 추가 파라미터는 `&` 으로 구분
`http://localhost:8080/request-param?username=hello&age=20`

### 서버에서 조회
- `HttpServletRequest`를 통해 조회함
```java
// (옛날) 전체 파라미터 조회하여 `while` 문으로 반복해서 조회
Enumeration<String> parameterNames = request.getParameterNames(); // 파라미터 이름들 모두 조회
Map<String, String[]> parameterMap = request.getParameterMap(); // 파라미터를 Map으로 조회
// (요즘) 전체 파라미터 조회
request.getParameterNames().asIterator()
                .forEachRemaining(paramName -> System.out.println(paramName + "=" + request.getParameter(paramName)));

String username = request.getParameter("username"); // 단일 파라미터 조회
String age = request.getParameter("age");
String[] usernames = request.getParameterValues("username"); // 이름이 같은 복수 파라미터 조회
```

- `username=hello&username=aaa`
  - 파라미터 이름은 하나이지만 값이 중복되면 같이 보내짐
  - 따라서 복수 파라미터 조회로 여러개 조회 가능
  - 만약 단일 파라미터 조회를 하게되면 `getParameterValues()`의 첫 번째 값을 반환

<br>

# POST HTML Form
- 특징
  - content-type: `application/x-www-form-urlencoded`
  - 메시지 바디에 쿼리 파라미터 형식으로 데이터 전달
    - `username=hello&age=20`

HTML 만들기
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<form action="/request-param" method="post">
    username: <input type="text" name="username"/>
    age: <input type="text" name="age"/>
    <button type="submit">전송</button>
</form>
</body>
</html>
```
- `application/x-www-form-urlencoded` 형식은 위 GET 쿼리 파라미터 형식과 같으므로 위의 조회 메서드를 그대로 사용 가능
- 클라이언트(웹 브라우저) 입장에서는 차이가 있지만 서버에서는 형식이 같으므로 차이가 없음
- `request.getParameter()`는 GET URL 쿼리 파라미터와 POST HTML Form 형식 둘 다 지원
  - GET URL 쿼리 파라미터 형식은 HTTP 메시지 바디를 사용하지 않기에 content-type이 없는 것이 차이점
  - POST HTML Form 형식은 HTTP 메시지 바디를 사용하기에 데이터가 어떤 형식인지 content-type을 꼭 지정해야 함

<br>

# HTTP 요청 데이터 - API 메시지 바디
### 단순 데이터(TEXT)일 때
- 문자 전송
  - POST
  - content-type: text/plain
  - message body: hello
- `InputStream`을 사용해서 직접 읽을 수 있음
```java
ServletInputStream inputStream = request.getInputStream();
String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8); // hello
```
- inputStream은 byte코드를 반환
- byte 코드를 우리가 읽을 수 있는 문자(String)으로 보려면 문자형식(Charset)을 지정해야 함
- utf-8 형식이 가장 많이 사용되는 형식

<br>

### JSON 일 때
- JSON 형식 전송
  - POST
  - content-type: application/json
  - message body: {"username": "hello", "age": 20}
- JSON 형식으로 파싱할 수 있게 객체 생성
```java
@Getter
@Setter
public class HelloData {
    private String username;
    private int age;
}
```
```java
ServletInputStream inputStream = request.getInputStream();
String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);// {"username": "hello", "age": 20}

// JSON 결과를 파싱해서 사용할 수 있는 자바 객체로 변환하기
ObjectMapper objectMapper = new ObjectMapper();

HelloData helloData = objectMapper.readValue(messageBody, HelloData.class);
helloData.getUsername(); // hello
helloData.getAge(); // 20
```
- JSON 결과를 파싱해서 사용할 수 있는 자바 객체로 변환하려면 Jackson, Gson 같은 JSON 변환 라이브러리를 추가해서 사용해야 함
- 스프링부트로 Spring MVC를 선택하면 기본으로 Jackson 라이브러리(`ObjectMapper`)를 함께 제공