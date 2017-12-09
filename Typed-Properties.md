CodeJohnny Supports Integer and Boolean Typed Properties.

Here is how to define a Typed Property in the XML Template Header. Notice the *type* is added to Boolean `addId` but that no type is required fo *outIdName* which is a **String**.

```
<properties>
    <property name="addId" value="true" type="java.lang.Boolean"
              description="include Primary Id in loop pattern"/>
    <property name="outIdName" value="user_id"
              description="return inserted record ID"/>
</properties>
```

## Defining the Property in the Class Constructor

All Typed Properties must be defined in the Contructor of the Template's Class.

```java
    public InsertProc(CodeJohnnyTemplate codeJohnnyTemplate) {
        this.addId = CodeJohnnyUtils.getBooleanProperty(codeJohnnyTemplate, "addId");
        this.outIdName = CodeJohnnyUtils.getStringProperty(codeJohnnyTemplate, "outIdName");
    }
```

*Note: We DO NOT need to add **String** properties to a Class Constructor unless we need to reference them in the Code Logic*

*Continue on to [Running CodeJohnny as an Executable Jar](Running-as-a-Jar)