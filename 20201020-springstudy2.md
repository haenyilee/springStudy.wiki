---
sort:
---

# Spring project시작하기


## web.xml

spring bean 


## app.xml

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

- xml은 클래스나 패키지 단위로 메모리 할당을 요청한다. 
-Annotaion : 