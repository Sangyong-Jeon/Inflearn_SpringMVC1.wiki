# 스프링 부트 서블릿 환경 구성

서블릿은 톰캣 같은 WAS를 직접 설치하고, 그 위에 서블릿 코드를 클래스 파일로 빌드해서 올린 다음 톰캣 서버를 실행하면 된다.

이 과정이 번거롭기 때문에 스프링 부트를 사용하여 구성합니다.

스프링 부트는 톰캣 서버를 내장하고 있으므로, 별도의 톰캣 서버 설치 없이 편리하게 서블릿 코드를 실행할 수 있습니다.

- `@ServletComponentScan`
  - 스프링 부트는 서블릿을 직접 등록해서 사용할 수 있도록 해당 어노테이션을 지원
  - 스프링 부트 시작하는 곳에 추가하면 됨

```java
@ServletComponentScan // 서블릿 자동 등록
@SpringBootApplication
public class ServletApplication {

    public static void main(String[] args) {
        SpringApplication.run(ServletApplication.class, args);
    }

}
```

### 서블릿 등록하기
- `@WebServlet` : 서블릿 애노테이션
  - name : 서블릿 이름
  - urlPatterns : URL 매핑
- `protected void service(HttpServletRequest request, HttpServletResponse response)`
  - HTTP 요청을 통해 매핑된 URL이 호출되면 서블릿 컨테이너는 해당 메서드를 실행함

```java
@WebServlet(name = "helloServlet", urlPatterns = "/hello")
public class HelloServlet extends HttpServlet {

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) {
    ...
    }
```

<br>

# 서블릿 컨테이너 동작 방식 설명
### 내장 톰캣 서버 생성
<img width="646" alt="image" src="https://user-images.githubusercontent.com/80039556/223588771-2fd16159-81da-4e51-83a9-0dbf8d49488f.png">

### WAS의 요청 응답 구조
<img width="649" alt="image" src="https://user-images.githubusercontent.com/80039556/223589289-c72c8c34-8060-4e52-8327-13c1ed960bb6.png">

- 스프링 부트를 실행하면 스프링 부트가 내장 톰캣 서버를 띄움
- 톰캣 서버는 내부에 서블릿 컨테이너 기능을 가지고 있으므로, 서블릿 컨테이너를 통해 서블릿을 생성함
- 이후 HTTP 요청을 하면, 서버는 `request`, `response` 객체를 만들어서 해당 URL과 매핑되어 있는 싱글톤으로 생성된 서블릿을 호출함
- 해당 서블릿의 `service` 메서드를 호출하면서 `request`, `response` 를 넘겨줌
- `service` 가 종료되면 WAS가 `response` 정보를 가지고 HTTP 응답 메시지를 만들어서 요청했던 곳에 반환해줌