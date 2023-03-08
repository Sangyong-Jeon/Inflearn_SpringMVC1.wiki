# HttpServletRequest 개요

- HTTP 요청 메시지를 개발자가 직접 구문분석(parsing)해서 사용해도 되지만 매우 번거로움
- 서블릿은 개발자가 HTTP 요청 메시지를 편리하게 사용할 수 있도록 HTTP 요청 메시지를 parsing 함
- parsing 후 결과를 `HttpServletRequest` 객체에 담아서 제공함

<img width="653" alt="image" src="https://user-images.githubusercontent.com/80039556/223590087-5dec403f-590c-45d1-927c-32a2a5ce7d7a.png">

위와 같은 HTTP 요청 메시지를 `HttpServletRequest` 를 통해 편리하게 조회할 수 있음

### 임시 저장소 기능
- 해당 HTTP 요청 시작부터 끝날 때 까지 유지되는 임시 저장소로 사용 가능
  - 저장 : `request.setAttribute(name, value)`
  - 조회 : `request.getAttribute(name)`

# HttpServletRequest 기본 사용법
```java
@WebServlet(name = "requestServlet", urlPatterns = "/request")
public class RequestHeaderServlet extends HttpServlet {

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        ...
    }
```

위 코드처럼 `localhost:8080/request` URL로 HTTP 요청이 오면 위 `service` 메서드가 호출된다.

이 때 `request`를 통해 각종 정보를 꺼내는 방법을 알아보자

```
POST /request HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

username=aaa
```

위와 같은 HTTP 요청이 온다고 가정하자

### start-line 정보
```java
request.getMethod(); // POST
request.getProtocol(); // HTTP/1.1
request.getScheme(); // http
request.getRequestURL(); // http://localhost:8080/request
request.getRequestURI(); // /request
request.getQueryString(); // username=aaa
request.isSecure(); // https 사용 유무
```

### Header 모든 정보
```java
// 옛날 방식으로 http 요청 정보 가져오기
Enumeration<String> headerNames = request.getHeaderNames();
while (headerNames.hasMoreElements()) {
    String headerName = headerNames.nextElement();
    System.out.println(headerName + ": " + headerName);
}

// 위 코드와 동일
request.getHeaderNames().asIterator()
    .forEachRemaining(headerName -> System.out.println(headerName + ": " + headerName));
```

결과
```
host: localhost:8080
connection: keep-alive
cache-control: max-age=0
sec-ch-ua: "Chromium";v="88", "Google Chrome";v="88", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
upgrade-insecure-requests: 1
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 11_2_0) AppleWebKit/537.36
(KHTML, like Gecko) Chrome/88.0.4324.150 Safari/537.36
accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signedexchange;v=b3;q=0.9
sec-fetch-site: none
sec-fetch-mode: navigate
sec-fetch-user: ?1
sec-fetch-dest: document
accept-encoding: gzip, deflate, br
accept-language: ko,en-US;q=0.9,en;q=0.8,ko-KR;q=0.7
```

### Header 편리한 조회
```java
// [Host 조회]
request.getServerName(); // localhost
request.getServerPort(); // 8080

// [Accept-Language 조회]
request.getLocales().asIterator()
        .forEachRemaining(locale -> System.out.println("locale = " + locale)); // locale = ko, locale = en_US, locale = en, locale = ko_KR
request.getLocale(); // ko

// [cookie 조회]
if (request.getCookies() != null) {
    for (Cookie cookie : request.getCookies()) {
        System.out.println(cookie.getName() + ": " + cookie.getValue());
    }
}

// [Content 조회]
request.getContentType(); // null
request.getContentLength(); // -1
request.getCharacterEncoding(); // UTF-8
```