CodeJohnny parses templates similarly to Mustache, but it does so by its own logic outside of Mustache. Mustache has been added to CodeJohnny as a separate function to handle tags like the following: `{{# listname }}{{/ listname }}`

## Using Mustache to output code blocks

First, here is an example of using Mustache in a CodeJohnny Template. Mustache is effective here to employ logic operations to control output. We define **doPopulate** as a property in our Template Header as a Boolean, so if false none of the code inside the Mustache tags is generated.

```java
{{#doPopulate}}
    private void populate{dataclass}(ResultSet rs, {dataclass} {lowerdataclass}) throws SQLException {
    {{~populateloop}}
    }
{{/doPopulate}}

```

Here is the header `doPopulate` property used with Mustache in this example.

```xml
<properties>
    ...
    <property name="doPopulate" value="true" type="java.lang.Boolean"
              description="generate populateUsers(rs..) y/n"/>
</properties>
```

## More Traditional Mustache Parsing

Mustache can also be used to output more traditional data objects like in this example. 

```
{{#users}}
    {{userId}} : {{firstName}} {{lastName}}
{{/users}}
```

Here we use a method in our Java Class with the name of `processMustache()`.

```java
public String processMustache(String content, CodeJohnnyTemplate codeJohnnyTemplate) 
        throws UnsupportedEncodingException, SQLException {
    Mustache m = getMustache(content);
    StringWriter sw = new StringWriter();
    Map<String, Object> model = new HashMap<>();
    model.put("users", codeJohnnyDb.getCodeJohnnyUsers());
    addBooleanProperties(model, codeJohnnyTemplate.getProperties());
    m.execute(sw, model);
    return sw.toString();
}
```

To use Mustache from our Java Class we must first add a `< mustache />` type (i.e. class) field in the template header.

![Mustache Template Header Field](http://codejohnny.com/x/wiki/cj1209e.png)

*Continue on to [Typed Properties](Typed-Properties)*