---
sort:
---

# Spring project시작하기


## web.xml

spring bean 


## app.xml
- DI
  - prefix : 경로명 
  - suffix : 확장자

baens - 클래스 등록

context

p


dtd를 불러오는
- namespaces에서 생성 후 체크 가능함


- 패키지 단위 등록 : `<context:component-scan base-package=""/>`
- 클래스 단위 등록 : 

```xml
<bean id="viewResolver"
	class="org.springframework.web.servlet.view.InternalResourceViewResolver"
		p:prefix="/"
		p:suffix="jsp"
/>
```

## MainController
- 위치 : 
- 사용자 정의 클래스를 모아서 관리한다.
- 클래스의 객체 생성부터 ~ 객체 소멸까지의 생성주기를 관리하는 것이다.
- 관계도 설정이 간단하다.
- 다른 클래스에 영향을 미치지 않는다.
- 의존성(결합성)이 낮은 프로그램 : 내가 수정했을 때 다른 기능에 영향을 끼치지 않는다. 
- 메모리할당 스프링에서 해서 메모리를 낭비하지 않는다.
- 싱글턴 패턴이다.


## spring 학습 순서
- xml : 클래스나 패키지 단위로 메모리 할당을 요청한다. 
- Annotaion : 클래스 찾기, 메소드 찾기
- Container : 클래스를 모아서 관리한다. 
  - ApplicationContext , application-context.xml
  - xml파서
- DI(Dependency Injection) : 주입, 즉 setter나 생성자 매개변수에 값을 채운다.
  - DL(Dependency Lookup) : 의존대상(사용할 객체)을 검색(lookup)을 통해 반환받는 방식
  - IOC(Inversion of Control) : 제어의 역행(역제어)
- AOP : 반복을 제거해줘서 자동호출을 할 수 있게 만든다. call-back함수와 비슷한 역할을 수행한다.
- ORM : Mapper, 즉 데이터 베이스를 연결할 때 사용한다.
- MVC : Web
- Spring5 : xml없이 순수 자바를 통해서 코딩할 수 있게 만든다. kotlin으로도 spring을 코딩할 수 있다.
