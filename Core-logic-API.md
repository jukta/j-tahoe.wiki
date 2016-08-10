### For compiled blocks BlockFactory can be used

``` java
BlockFactory blockFactory = new BlockFactory();

blockFactory.create("test.MyBlock").body(new Attrs()).toHtml();
```
see [compilation blocks with Maven] (https://github.com/jukta/j-tahoe/wiki)

### Compile and instantiate blocks at runtime
JDK tools.jar library required in classpath (should be used JDK instead of JRE as runtime)

``` java
BlockFactory blockFactory = new RuntimeBlockFactory(new XmlBlockModelProvider("blocks"));

blockFactory.create("test.MyBlock").body(new Attrs()).toHtml();
````
all blocks under "blocks" folder are compliled and loaded by specific class loader

``` java
blockFactory.getClassLoader();
````

#### Data Handlers

Data handler is data controller assigned to particular block. It helps to granulate data model for rendering big resusable blocks.

``` xml
<th:block name="MyBlock" dataHandler="testDataHandler">
    ${var}
</th:block>
```

"testDataHandler" is called before rendering of "MyBlock". 

``` java 
Attrs attrs = new Attrs();
attrs.setDataHandlerProvider(new DataHandlerProvider() {
    @Override
    public Attrs getData(String dataHandler, Attrs attrs) {
        return attrs.set("var", "Hello World!!!");
    }
});
```

