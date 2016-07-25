### For compiled blocks BlockFactory can be used

``` java
BlockFactory blockFactory = new BlockFactory();

blockFactory.create("test.MyBlock").body(new Attrs()).toHtml();
```
see [compilation blocks with Maven] (https://github.com/jukta/j-tahoe/wiki)

### Compile and instantiate blocks at runtime

``` java
BlockFactory blockFactory = new RuntimeBlockFactory(new XmlBlockModelProvider("blocks"));

blockFactory.create("test.MyBlock").body(new Attrs()).toHtml();
````
all blocks under "blocks" folder are compliled and loaded by specific class loader

``` java
blockFactory.getClassLoader();
````

