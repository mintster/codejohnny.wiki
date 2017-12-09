In this section we will look at examples of generating Java code in Java.

## Methods

The most simple of examples is from our POJO Template where we are creating our list of Private Properties based on the fields of our Data Table, or in our example, `codejohnny_users`.

We'll start with the output, which is the following:

```java
public Long userId;
public String firstName;
public String lastName;
```

Our Template XML Code is a Java Method and represented as simply this.

```
{{~propertyloop}}
```

We define that method in the XML Template header `< methods />` area like this. The *type* property is our full Class Name.

```xml
<methods>
	<method name="propertyloop" 
        method="propertyLoop" 
        type="com.codejohnny.templates.java.pojo.Pojo"
		pattern="public int userId;" />
    ...
</methods>
```

Our Java Method looks like this.

```java
/**
 * <P>Generates Variable Declarations. Typically used with a POJO.</P>
 * 
 * <B>Sample Output:</B>
 * <PRE>
 *	public int columnPosition;
 *	public String columnName;
 *	public long datatypeLength;
 *	public Boolean isPrimary;
 *</PRE>
 *
 *@param codeJohnnyTemplate XML file
 *@return String
 *
 */
public String propertyLoop(CodeJohnnyTemplate codeJohnnyTemplate) {

	StringBuilder loopContent = new StringBuilder(StringUtils.EMPTY);
	String loopPattern = "public %s %s;\n";
	String loopPopulatedPattern = StringUtils.EMPTY;
	
	for (CodeJohnnyColumn codeJohnnyColumn : codeJohnnyTemplate.getColumns()) {
		loopPopulatedPattern = String.format(loopPattern, codeJohnnyColumn.javaDatatype,
				codeJohnnyColumn.columnCamelCase);
		loopContent.append(loopPopulatedPattern);
	}

	return loopContent.toString();
	

}
```

*Continue on to [Mustache and CodeJohnny](Mustache-and-CodeJohnny)*