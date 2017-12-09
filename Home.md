## Welcome to the CodeJohnny Wiki!

CodeJohnny is a template-based Code Generation Application where you populate `{{mustache-like}}` tags in pure Java. CodeJohnny can generate code in any language for things like data retrieval, SQL Scripts and Procedures, POJOs and Builder patterns. 

CodeJohnny's XML templates support **Typed Properties**, **Variables**, **Methods** and **Mustache Parsing**. 
- **Typed Properties** like Booleans and Integers enable logical operations in our templates. 
- **Variables** are used to replace `{singleBracket}` tags and 
- **Methods** replace tags represented as`{{~doubleBracket}}` tags. 
- **Mustache Parsing** is performed last on `{{#doubleBracket}}{{/doubleBracket}}` tag groups. 
- **Built-in tags** are included, like `{pluraldataclass}`, `{primarykey}`, and others, with 
- **Global properties** defined in `globalproperties.xml.`

*See [Getting Started](Getting-Started) for instructions on installing CodeJohnny*

## Sample Template

Here is a sample template which creates a POJO from a MySQL Datasource, typically a `table` or a `view`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<template>
	<name>Create Container Object Class</name>
	<description>
		Creates Container Object from MySql or PostreSQL table
	</description>
	<dataclass>JsonTwitterUser</dataclass>
	<datatable>z_tweets_users</datatable>
	<connection>mysql.codejohnnydb</connection>
	<properties>
		<property name="packagename" value="com.nixmash.jangles.dto"
			  description="POJO Package Name. ex: '[com.nixmash.dto].UserDTO'" />
	</properties>
	<methods>
		<method name="propertyloop" method="propertyLoop" type="com.codejohnny.templates.java.pojo.Pojo"
			pattern="public int userId;" />
		<method name="gettersetterloop" method="gettersetterLoop" type="com.codejohnny.templates.java.pojo.Pojo"
			pattern="public void setName(String name)...public String getName()..." />		
	</methods>
	<content><![CDATA[

package {packagename};

import java.sql.Timestamp;
import java.sql.Date;
import java.sql.Time;
import java.math.BigDecimal;

public class {dataclass} {

	public {dataclass}() {}

	// region properties

	{{~propertyloop}}

	// endregion

	// region getters/setters

	{{~gettersetterloop}}

	// endregion

}

]]>
	</content>
</template>
```

## Project Structure

Since CodeJohnny is a pure Java Code Generation platform you will want to work with the project open to add or modify templates. Here is the project layout shown in IntelliJ IDEA.

![CodeJohnny Project Layout](http://codejohnny.com/x/wiki/cj1208a.png)

## Java and Template Association

Each CodeJohnny XML Template has its own Java Class, where you can add custom methods and typed properties to add logic controls. Here we see that corollary.

![CodeJohnny Template and associated Java Class](http://codejohnny.com/x/wiki/cj1208b.png)

*continued...*

 