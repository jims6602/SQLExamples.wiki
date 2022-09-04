Welcome to the SQLExamples wiki!
***
# Introduction 

SQL is a database computer language designed for the retrieval and management of data in a relational database. SQL stands for Structured Query Language. SQL is Structured Query Language, which is a computer language for storing, manipulating and retrieving data stored in a relational database.

SQL is the standard language for Relational Database System. All the Relational Database Management Systems (RDMS) like MySQL, MS Access, Oracle, Sybase, Informix, Postgres and SQL Server use SQL as their standard database language.

# Version Number 
  
```SQL
SELECT * FROM v$version;
```

![Oracle Version Number](https://github.com/cusey/ImageForWiki/blob/master/General_Information/OracleVersionNumber.png)

# How to unlock Sample HR database in oracle
For working with tutorial of oracle Introduaction to oracle/sql you need to work on the tables which is locked in oracle. for Unlocking these tables you have to follow these steps

1. Login in sqlplus or sqlplus or isqlplus as a user “system” with respective password.

2. Execute the following command

ALTER USER HR IDENTIFIED BY password ACCOUNT UNLOCK;

here password is your passord which you want to use for your account remember this password for further use.

3. Login in with user HR with password specified above

Now you can use all tables specified in tutorial.


## DDL - Data Definition Language  
1. CREATE -  Creates a new table, a view of a table, or another object in the database.  
2. ALTER - Modifies an existing database object, such as a table.  
3. DROP - Deletes an entire table, a view of a table or other objects in the database.  

## DML - Data Manipulation Language  
1. SELECT - Retrieves certain records from one or more tables.   
2. INSERT - Creates a record.    
3. UPDATE - Modifies records.  
4. DELETE - Deletes records.   

## DCL - Data Control Language

1. GRANT - Gives a privilege to user.  
2. REVOKE - Takes back privileges granted from user.  

## Data Integrity  
The following categories of data integrity exist with each RDBMS −

1. Entity Integrity − There are no duplicate rows in a table.

2. Domain Integrity − Enforces valid entries for a given column by restricting the type, the format, or the range of values.

3. Referential integrity − Rows cannot be deleted, which are used by other records.

4. User-Defined Integrity − Enforces some specific business rules that do not fall into an entity, domain or referential integrity.

## Database Normalization  
Database normalization is the process of efficiently organizing data in a database. There are two reasons for this normalization process −

1. Eliminating redundant data, for example, storing the same data in more than one table.

2. Ensuring data dependencies make sense.

## Normalization Process  

1.  1NF - Each cell has single-value.( i.e. there are no repeating groups or arrays ) 

![1NF](https://github.com/cusey/ImageForWiki/blob/master/SQLExamples/1NF.png)

2. 2NF - if the table is in 1NF and if all non-key attributes are FULL functionally dependent on all of the key.

![2NF_Before](https://github.com/cusey/ImageForWiki/blob/master/SQLExamples/2NF_Before.png)

This table has a composite primary key [Customer ID, Store ID]. The non-key attribute is [Purchase Location]. In this case, [Purchase Location] only depends on [Store ID], which is only part of the primary key. Therefore, this table does not satisfy second normal form.

To bring this table to second normal form, we break the table into two tables, and now we have the following:

![2NF_After](https://github.com/cusey/ImageForWiki/blob/master/SQLExamples/2NF_After.png)

What we have done is to remove the partial functional dependency that we initially had. Now, in the table [TABLE_STORE], the column [Purchase Location] is fully dependent on the primary key of that table, which is [Store ID].

3. 3NF - if the table is in 2NF and if it has no transitive dependencies.

![3NF](https://github.com/cusey/ImageForWiki/blob/master/SQLExamples/3NF.png)

# Joins  

![Types of Joins](https://github.com/cusey/ImageForWiki/blob/master/SQLExamples/TypesJoins.png)



# References  
[YouTube - Basic Concept of Database Normalisation - Simple Explanation for Beginners](https://www.youtube.com/watch?time_continue=18&v=xoTyrdT9SZI)



