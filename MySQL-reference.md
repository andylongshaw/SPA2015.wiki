[Home](Home)

Some things you may find useful.

## Basic SELECT syntax
Example of a simple select:

    SELECT * from users where name = ’fred’

You can use logical operators on this such as AND and OR:

    SELECT * from users where name = ’fred’ OR uid = 4

## Comments
You can comment out the SQL on the rest of the line by including either a "-- " sequence or a "# "

## UNION syntax

The UNION operator is used to combine the result-set of two or more SELECT statements. Each SELECT statement must have the same number of columns and the columns must have similar data types.

For example, assuming a table for Customers and a table for Suppliers both containing a City field, the following will extract all cities:
 
    SELECT City FROM Customers
    UNION
    SELECT City FROM Suppliers
    ORDER BY City;

## Concatenating values
You can use CONCAT to concatenate a set of values, for example:

    CONCAT(customer_number, ' ', surname);


## References
* [MySQL 5.6 syntax reference] (http://dev.mysql.com/doc/refman/5.6/en/sql-syntax.html)
* [W3 Schools sql tutorial] (http://www.w3schools.com/sql/default.asp)