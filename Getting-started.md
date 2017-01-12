### Installation

Maven dependency:

``` xml        
    <dependency>
        <groupId>com.jukta</groupId>
        <artifactId>j-tahoe</artifactId>
        <version>1.0.0</version>
    </dependency>
```

find latest version in maven central repository: 

### Sample App

XML block definition
``` xml
<th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns="http://www.w3.org/1999/xhtml" 
         xmlns:lc="." namespace="test">
    <th:block name="SimpleBlock">
        <div class="a">
            <span id="b">${myVar}</span>
        </div>
    </th:block>
</th:root>
```
save it under blocks/test.xth in your classpath

``` java
BlockFactory blockFactory = new RuntimeBlockFactory(new XthBlockModelProvider());
Attrs attrs = new Attrs().set("myVar", "hello");
String html = blockFactory.ceate("test.SimpleBlock").body(attrs).toHtml();
```
