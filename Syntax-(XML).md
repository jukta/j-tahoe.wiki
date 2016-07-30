### Simple block

- - -

file __myfile.xml__
```xml
    <th:root xmlns:th="http://svsoft.net/tahoe/schema" namespace="myfile">
    
      <th:block name="simple">
        <div>
          my text is ${my-text}
        </div>
      </th:block>
    
    </th:root>
```
The following example demonstrates how to use this block:
```xml
    <th:root xmlns:th="http://svsoft.net/tahoe/schema"
             xmlns:my="myfile">

      <th:block name="simple1">
        <my:simple my-text="hello"/>
      </th:block>
    
    </th:root>
```
### Import

- - -
```xml
    <sv:root xmlns:th="http://jukta.com/tahoe/schema" 
             xmlns:my="myfile">
```
This tag helps to associate xml file with some prefix. Using this prefix the blocks specified in this file can be called as follows:
```xml
    <my:simple my-text="hello"/>
```
To call any block specified in the same file you should use prefix defined in root tag:
```xml
    <th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns:lc=".">
```
### Inheritance with anonymous placeholder

- - -
```xml
    <th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns:lc=".">
    
      <th:block name="parentBlock">
        <div>
          <th:def/>
        </div>
      </th:block>
    
      <th:block name="childBlock" parent="lc:parentBlock">
        <p>
            this text will be wrapped by div form parentBlock
        </p>
      </th:block>
    
    </th:root>
```
Result of rendering “childBlock”
```html
    <div>
      <p>
        this text will be wrapped by div form parentBlock
      </p>
    </div>
```
### Inheritance with named placeholder

- - -
```xml
    <sv:root xmlns:sv="http://svsoft.net/tahoe/schema" pref="lc">
    
      <sv:block name="parentBlock">
        <div>
          <sv:def name="placeholder1"/>
        </div>
        <sv:def name="placeholder2"/>
      </sv:block>
    
      <sv:block name="childBlock1" parent="lc:parentBlock">
        <sv:def name="placeholder1">
          this is text to be placed to placeholder 1
        </sv:def>
      </sv:block>
    
      <sv:block name="childBlock2" parent="lc:childBlock1">
        <sv:def name="placeholder2">
          this is text to be placed to placeholder 2
        </sv:def>
      </sv:block>
    
    </sv:root>
```
Result of rendering "childBlock2"
```html
    <div>
      this is text to be placed to placeholder 1
    </div>
    this is text to be placed to placeholder 2
```
### Using parent

- - -
```xml
    <sv:root xmlns:sv="http://svsoft.net/tahoe/schema" pref="lc">
    
      <sv:block name="parentBlock">
        <div>
          <sv:def name="placeholder1">
            some text inside parent
          <sv:def/>
        </div>
      </sv:block>
    
      <sv:block name="childBlock" parent="lc:parentBlock">
        <sv:def name="placeholder1">
            some text inside child
            <sv:parent/>
        </sv:def>
      </sv:block>
    
    </sv:root>
```
the result of rendering childBlock:
```html
    <div>
      some text inside child
      some text inside parent
    </div>
```
### Include script

- - -
```xml
    <sv:block name="test">
      <sv:script>
        attrs.myvar = "hello";
      </sv:script>
      ${myvar}
    </sv:block>
```
### For

- - -
```xml
    <sv:block name="test">
      <sv:for var="i" in="${someObject}">
        ${someObject[i]}
      </sv:for>
    </sv:block>
```
### If

- - -
```xml
    <sv:block name="test">
      <sv:if exp="${myVar == 'hello'}">
        ...
      </sv:if>
    </sv:block>
```
### Set variable

- - -
```xml
    <sv:block name="test">
      <sv:set name="myVar" value="hello" override="false"/>
    </sv:block>
```

### Include

- - -
```xml
    <sv:block name="test">
      --
    </sv:block>
```