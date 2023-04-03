이전에 만들었던 MVC 프레임워크 구조와 비교해보자.

### 직접 만든 MVC 프레임워크 구조
<img width="640" alt="image" src="https://user-images.githubusercontent.com/80039556/229389138-d1e82bc1-d2ff-40c2-b596-989ec7fc4ffd.png">

### Spring MVC 구조
<img width="642" alt="image" src="https://user-images.githubusercontent.com/80039556/229389160-4164c22d-5746-4cbb-9393-5b6853f73d53.png">

### DispatcherServlet 구조 살펴보기
- `org.springframework.web.servlet.DispatcherServlet`
- 스프링 MVC도 프론트 컨트롤러 패턴으로 구현됨
- 스프링 MVC 프론트 컨트롤러가 바로 디스패처 서블릿(DispatcherServlet)
- 디스패처 서블릿이 스프링 MVC의 핵심

### DispatcherServlet 서블릿 등록
- `DispatcherServlet`도 부모 클래스에서 `HttpServlet` 을 상속받아서 사용하고, 서블릿으로 동작함
- DispatcherServlet -> FrameworkServlet -> HttpServletBean -> HttpServlet
- 스프링부트는 DispatcherServlet을 서블릿으로 자동 등록하면서 모든 경로(`urlPatterns="/"`)에 대해서 매핑함
- 서블릿이 호출되면 `HttpServlet` 이 제공하는 `service()` 가 호출됨
- 스프링 MVC는 DispatcherServlet의 부모인 FrameworkServlet에서 service()를 오버라이드함
- FrameworkServlet의 service()를 시작으로 여러 메서드가 호출되면서 DispatcherServlet.doDispatch()가 호출됨

### 스프링 MVC 동작순서
1. 핸들러 조회 : 핸들러 매핑을 통해 요청 URL에 매핑된 핸들러(컨트롤러) 조회
2. 핸들러 어댑터 조회 : 핸들러를 실행할 수 있는 핸들러 어댑터 조회
3. 핸들러 어댑터 실행 : 핸들러 어댑터 실행
4. 핸들러 실행 : 핸들러 어댑터가 실제 핸들러를 실행함
5. ModelAndView 반환 : 핸들러 어댑터는 핸들러가 반환하는 정보를 ModelAndView로 변환하여 반환
6. viewResolver 호출 : 뷰 리졸버를 찾고 실행함
  - JPS의 경우, InternalResourceViewResolver가 자동 등록되어 사용됨
7. View 반환 : 뷰 리졸버는 뷰의 논리 이름을 물리 이름으로 변경하고, 렌더링 역할을 담당하는 뷰 객체를 반환함
  - JSP의 경우, InternalResourceView(JstlView)를 반환하는데, 내부에 forward() 로직이 있음
8. 뷰 렌더링 : 뷰를 통해서 뷰를 렌더링 함

### 인터페이스 살펴보기
- 스프링 MVC 강점은 DispatcherServlet 코드의 변경 없이, 원하는 기능을 변경 및 확장 가능
- 대부분 확장 가능하게 인터페이스로 제공함
- 이 인터페이스들만 구현해서 DispatcherServlet에 등록하면 커스텀 컨트롤러 만들 수 있음

### 주요 인터페이스 목록
- 핸들러 매핑 : `org.springframework.web.servlet.HandlerMapping`
- 핸들러 어댑터 : `org.springframework.web.servlet.handlerAdapter`
- 뷰 리졸버 : `org.springframework.web.servlet.ViewResolver`
- 뷰 : `org.springframework.web.servlet.View`

> - 스프링 MVC는 코드가 매우 많고 복잡해서 내부 구조를 상세히 파악하기 힘듬
> - 스프링 MVC는 이미 많은 개발자의 요구사항에 맞추어 기능을 확장했으므로 우리가 직접 구현하는 일은 크게 없음