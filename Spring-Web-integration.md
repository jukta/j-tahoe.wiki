### Basic configuration

Example **dispatcher-servlet.xml**

``` xml
...
<mvc:annotation-driven/>
<mvc:resources mapping="/resources/**"
			   location="classpath:/css/"
			   cache-period="10000" />

<mvc:interceptors>
	<mvc:interceptor>
		<mvc:mapping path="/resources/all.css"/>
		<bean class="com.jukta.jtahoe.springmvc.CssInterceptor">
			<property name="blocksFolder" value="blocks"/>
		</bean>
	</mvc:interceptor>
	<mvc:interceptor>
		<mvc:mapping path="/resources/all.js"/>
		<bean class="com.jukta.jtahoe.springmvc.JsInterceptor">
			<property name="blocksFolder" value="blocks"/>
		</bean>
	</mvc:interceptor>
</mvc:interceptors>

<!--<bean id="viewResolver" class="com.jukta.jtahoe.springmvc.JTahoeViewResolver"/>-->

<bean id="viewResolver" class="com.jukta.jtahoe.springmvc.JTahoeRuntimeViewResolver">
	<property name="blocksFolder" value="blocks"/>
</bean>
...
```

Spring MVC controller

``` java
@Controller
public class TestController {
    @RequestMapping("/index")
    public String index(Model model) {
        model.addAttribute("var", "Hello World!"); // attributes for block rendering
        return "test.TestBlock"; //Block name
    }
}
```
### Data handlers configuration

``` xml
<th:block name="TestBlock" dataHandler="testDataHandler">
...
</th:block>
```
configurate data handler bean in spring context,
must implement **com.jukta.jtahoe.DataHandlerProvider**

``` java
<bean id="testDataHandler" class="test.TestDataHandler">
...
</bean>
```



