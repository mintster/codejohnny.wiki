In [Getting Started](Getting-Started) we generated a simple POJO with CodeJohnny. Now we'll learn more about how that Code was generated.

## Putting It All Together

If you recall from the [Home](Home) page we mentioned that CodeJohnny was originally designed to generate JDBC boilerplate code, so it excels in patterns like the following:

```java
private void populateUser(ResultSet rs, User user) throws SQLException {
    user.setUserId(rs.getLong("user_id"));
    user.setFirstName(rs.getString("first_name"));
    user.setLastName(rs.getString("last_name"));
}
```

The template code for the above `populateUser()` method looks like this:

```java
private void populate{dataclass}(ResultSet rs, {dataclass} {lowerdataclass}) 
            throws SQLException {
    {{~populateloop}}
}
```

Here we see CodeJohnny template tag parsing in action, where `{dataclass}` is **User** and defined in the template header along with the MySQL table we're using to populate our POJO, `codejohnny_users` in the database with the connection name `mysql.codejohnnydb`.

```xml
<dataclass>User</dataclass>
<datatable>codejohnny_users</datatable>
<connection>mysql.codejohnnydb</connection>
...
```

`{lowerdataclass}` is one of several built-in "CodeJohnny Base Variables." Others include:

```
{pluraldataclass}
{lowerpluraldataclass}
{lowerprimarykeycamelcase}
{primarykey}
```

## And the POJO

And here's the end result of our POJO.xml.

```java
package com.nixmash.jangles.dto;

import java.sql.Timestamp;
import java.sql.Date;
import java.sql.Time;
import java.math.BigDecimal;

public class User {

    public User() {}

    // region properties

    public Long userId;
    public String firstName;
    public String lastName;

    // endregion

    // region getters/setters

    public Long getUserId() {
        return userId;
    }

    public void setUserId(Long userId) {
        this.userId = userId;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    // endregion

}
```

*Continue on to [Data-Centric CodeJohnny](Data-Centric-CodeJohnny)*
