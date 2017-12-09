In this section we'll go a little deeper into template parsing.

## Tag Types

CodeJohnny XML templates have the following types of tags. 

- **Typed Properties** -- Booleans and Integers that enable logical operations in our templates. `{singleBracket1}`
- **Variables** -- Strings in XML Template header to replace `{singleBracket}` tags 
- **Methods** -- tags entered`{{~doubleBracket}}` that are replaced by Java Method in the Template's Java Class 
- **Mustache Parsing** is performed last on `{{#doubleBracket}}{{/doubleBracket}}` tag groups. 
- **Built-in base tags** are included, like `{pluraldataclass}`, `{primarykey}`, and others, with 
- **Global properties** defined in `globalproperties.xml.`

## Tag Parsing Order

CodeJohnny Template tags are parsed in the following order.

1. -- Method tags in form of `{{~ method1 }}`, `{{~ method2 }}`
2. -- CodeJohnny base properties - `{baseclass}`, `{dataclass}`, `{lowerpluraldataclass}`, etc
3. -- Custom properties from template.xml file - `{var1}`, `{var2}`, etc
4. -- Global properties from `/config/globalproperties.xml` - `{global1}`, `{global2}`, etc
5. -- Mustache regions `{{# listname }}{{/ listname }}`

## CodeJohnnyUtils

The following Utilities are also available in the form of `CodeJohnnyUtils.utilsMethod()`

![CodeJohnnyUtils Class Structure](http://codejohnny.com/x/wiki/cj1209d.png)

*Continue on to [Java Code Examples](Java-Code-Examples)*



