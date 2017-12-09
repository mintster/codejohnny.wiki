As we covered previously, CodeJohnny is very "data-centric" and originally designed to generate JDBC boilerplate and supporting code. One of the important capabilities of CodeJohnny is converting MySQL datatypes and column names to Java. Here is the CodeJohnny table used in that conversion, installed in the CodeJohnny Setup Script.

![CodeJohnny codejohnny_types table](http://codejohnny.com/x/wiki/cj1209a.png)

Back to the example of creating a POJO with our`codejohnny_users` table, creating a POJO Class named `User.`  Here is our table schema.

![codejohnny_users table](http://codejohnny.com/x/wiki/cj1209b.png)

When we execute CodeJohnny here are the properties we have available for the `user_id` column. Notice that it is our Primary Key `isPrimary`, its SQL datatype is `bigint` and its Java datatype is `Long`.

![user_id column properties](http://codejohnny.com/x/wiki/cj1209c.png)

*Continue on to [Template Deep Dive](Template-Deep-Dive)*

