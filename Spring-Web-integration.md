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

<bean id="viewResolver" class="com.jukta.jtahoe.springmvc.JTahoeRuntimeViewResolver"/>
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
must implement **com.jukta.jtahoe.DataHandler**

``` java
<bean id="testDataHandler" class="test.TestDataHandler">
...
</bean>
```
### Async Data handlers

It is possible to configure asynchronous data handling, in this case data handlers collect data for blocks in parallel in separate threads. It helps to decrease rendering time when many resources calls required to collect data for rendering:

``` java
<bean id="executor" 
      class="org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor">
    <property name="corePoolSize" value="5" />
    <property name="maxPoolSize" value="10" />
    <property name="WaitForTasksToCompleteOnShutdown" value="true" />
</bean>

<bean id="viewResolver" class="com.jukta.jtahoe.springmvc.JTahoeRuntimeViewResolver">
    <property name="executor" ref="executor"/>
</bean>
```

data handler method `async()` must return **true** for async running

``` java
public class TestDataHandler implements DataHandler {

    @Override
    public Attrs getData(Attrs attrs) {
        return attrs.set("b", "hello from data handler");
    }

    @Override
    public boolean async() {
        return true;
    }
}
```