Getting started using CodeJohnny is very simple.

### 1. Run MySQL Install Script

CodeJohnny was originally created to generate JDBC boilerplate code, so it has a data-centric design a requires either 

1. A MySQL database used solely for Code Generation or 
2. CodeJohnny data objects added to your application's database. 

For either approach start by running the MySQL setup script located in `/install/sql.`

### 2. Configure Database Connection in XML Properties File

Next configure your MySQL Connection properties located in `/resources/connections.xml.`  The Connections XML file has a`<name />` field with the logical form of [SQLENGINE].[DB], or in our example `"mysql.codejohnnydb"` where "mysql" is the SQL Engine and `"codejohnnydb"` is the database name.

### Generating Your First Template

Here's an overview on how to generate your first template. We'll start with creating a Plain Old Java Object, or POJO, using the sample template on the Wiki [Home](Home) page.

1. Okay, so far we've run our MySQL Installation Script and configured our MySQL Connection in `/resources/connections.xml`. 
2. We need a SQL Table for the POJO so we'll use the`CodeJohnny_Users` table included in the setup script.
3. The Template for our POJO is `/templates/java/pojo/pojo.xml.` We open the .XML template, enter `User` as our dataclass, `codejohnny_users` as our table, and the connections.xml `<name />` value we entered above, `mysql.codejohnnydb`.
4. Finally, we enter our Template location in our `Launcher` class as our `template` value, or `java/pojo/pojo.xml.`
5. When we run the app in our IDE the `User` POJO magically appears in our output window, which we would then copy-paste into a new class file.

*Continue on to [Using CodeJohnny](Using-CodeJohnny)*