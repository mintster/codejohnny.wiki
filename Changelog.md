### v 2.0.5 - December 8, 2017

- **CodeJohnny** repository goes public with full Engine and Client source code.
- **CodeJohnny Wiki** created and online on GitHub.

### v 2.0.4 - September 18, 2017

- **Mustache Parsing** now supported for object list tags `{{# objects}}...{{/ objects}}` 
- `{{~ methodName }}` is the new tag format for Methods

### v 2.0.3 - September 15, 2017

- `dbexecute.xml` for executing JDBC in Jangles Method
-  `type=java.lang.String` removed from Template `<Properties />`. `type` only required for *Boolean* and *Integer* types. Will not parse Template {tags} if present.
 
### v 2.0.2 - September 13, 2017

- `dbretrieve.xml` improvements with `isCallableStatement` option
- Integer CodeJohnny Template Property Type now supported

### v 2.0.1 - September 8, 2017

- `coltypeswitch.xml` template to create CodeJohnny Template Methods that loops over SqlColumnType
- Improved README

### v 2.0.0 - September 4, 2017

- Guice Redesign
- Logical Operators added to Templates as Java Type `Ex: if (addPrimaryId)...`
- Better Local and External Configuration switching
- `dbinsertproc.xml` template for entering data with MySQL Stored Proc
- `insertproc.xml` template to generate the MySQL Stored Proc
- `builder.xml` template for creating POJO Builder Pattern in Java

### v1.5.0 - August 24, 2017

- Fix for `DataColumn.IsRequired` to determine if field is nullable - updated stored proc `p_codejohnny_columns_get`
- `mysqlInsert.xml` template for creating and returning new DTO objects into MySQL

*Return to [Top](Changelog)*
