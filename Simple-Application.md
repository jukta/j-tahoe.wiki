XML block definition
``` xml
<sv:root xmlns:sv="http://svsoft.net/tahoe/schema" xmlns="http://www.w3.org/1999/xhtml" 
         xmlns:lc="." namespace="test">
    <sv:block name="SimpleBlock">
        <div class="a">
            <span id="b">${myVar}</span>
        </div>
    </sv:block>
</sv:root>
```
save it under blocks/test.xml

``` java
BlockFactory blockFactory = new RuntimeBlockFactory(new XmlBlockModelProvider("blocks"));
String html = blockFactory.ceate("test.SimpleBlock").body(new Attrs().set("myVar", "hello")).toHtml();
```
