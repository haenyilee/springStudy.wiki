
web.xml

spring bean 


app.xml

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