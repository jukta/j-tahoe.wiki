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
    <th:root xmlns:th="http://jukta.com/tahoe/schema" 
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
    <th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns:lc="." namespace="test">
    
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
Result of rendering “test.childBlock”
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
    <th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns:lc="." namespace="test">
    
      <th:block name="parentBlock">
        <div>
          <th:def name="placeholder1"/>
        </div>
        <th:def name="placeholder2"/>
      </th:block>
    
      <th:block name="childBlock1" parent="lc:parentBlock">
        <th:def name="placeholder1">
          this is text to be placed to placeholder 1
        </th:def>
      </th:block>
    
      <th:block name="childBlock2" parent="lc:childBlock1">
        <th:def name="placeholder2">
          this is text to be placed to placeholder 2
        </th:def>
      </th:block>
    
    </th:root>
```
Result of rendering "test.childBlock2"
```html
    <div>
      this is text to be placed to placeholder 1
    </div>
    this is text to be placed to placeholder 2
```
### Using parent

- - -
```xml
    <th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns:lc="." namespace="test">
    
      <th:block name="parentBlock">
        <div>
          <th:def name="placeholder1">
            some text inside parent
          <th:def/>
        </div>
      </th:block>
    
      <th:block name="childBlock" parent="lc:parentBlock">
        <th:def name="placeholder1">
            some text inside child
            <th:parent/>
        </th:def>
      </th:block>
    
    </th:root>
```
the result of rendering "test.childBlock":
```html
    <div>
      some text inside child
      some text inside parent
    </div>
```
### For

- - -
```xml
    <th:block name="test">
      <th:for var="i" in="${list}">
        ${i}
      </th:for>
    </th:block>
```
### If

- - -
```xml
    <th:block name="test">
      <th:if exp="${myVar == 'hello'}">
        ...
      </th:if>
    </th:block>
```
### Set variable
*override* parameter allows to override existing variable.
Default visibility scope - local block
- - -
```xml
    <th:block name="test">
      <th:set name="myVar" value="hello" override="false"/>
    </th:block>
```
*GLOBAL* visibility scope - all blocks
- - -
```xml
    <th:block name="test">
      <th:set name="myVar" value="hello" visibility="GLOBAL" override="false"/>
    </th:block>
```
### Unset variable
Allow to unset LOCAL or GLOBAL variable.
Default visibility scope - unset local block variable
- - -
```xml
    <th:block name="test">
      <th:unset name="myVar"/>
    </th:block>
```
*GLOBAL* visibility scope - unset global variable for the all blocks
- - -
```xml
    <th:block name="test">
      <th:unset name="myVar" visibility="GLOBAL"/>
    </th:block>
```

### Set block reference

Allows to set block reference as variable. 
- - -
```xml
    <th:block name="test">
        <th:def>
            test
        </th:def>
    </th:block>

    <th:block name="test2">
        <th:set name="varName">
            <lc:test>
               test2
            </lc:test>
        </th:set>
    </th:block>
```
Reference to the block test with *test2* content will be saved in *varName* variable.
Thus reference could be used into *Include* tag, see below.

### Include
Allows to include block by reference. *varName* variable should be set with a block reference.
- - -
```xml
    <th:block name="test3">
      <th:include ref="${varName}"/>
    </th:block>
```

### Using tag + tagAttr

- - -
```xml
    <th:root xmlns:th="http://jukta.com/tahoe/schema" xmlns:lc="." namespace="test">
    
      <th:block name="SomeBlock">
        <th:tag name="!DOCTYPE">
          <th:tagAttr name="html"/>
        </th:tag>
      </th:block>

    </th:root>
```
Result of rendering "test.SomeBlock"
```html
    <!DOCTYPE html>
```