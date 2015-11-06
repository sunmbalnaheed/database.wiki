
### SQL Commands:
 The standard SQL commands to interact with relational databases are CREATE, SELECT, INSERT, UPDATE, DELETE and DROP. These commands can be classified into groups based on their nature:
##  DDL - Data Definition Language: 
Command Description 
CREATE Creates a new table, a view of a table, or other object in database 
ALTER Modifies an existing database object, such as a table. 
DROP Deletes an entire table, a view of a table or other object in the database. 
## DML - Data Manipulation Language: 
Command Description 
INSERT Creates a record 
UPDATE Modifies records 
DELETE Deletes records

# What are the difference between DDL, DML and DCL commands?
 
## DDL

Data Definition Language (DDL) statements are used to define the database structure or schema. Some examples:
CREATE - to create objects in the database
ALTER - alters the structure of the database
DROP - delete objects from the database
TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed
COMMENT - add comments to the data dictionary
RENAME - rename an object

## DML

Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples:
SELECT - retrieve data from the a database
INSERT - insert data into a table
UPDATE - updates existing data within a table
DELETE - deletes all records from a table, the space for the records remain
MERGE - UPSERT operation (insert or update)
CALL - call a PL/SQL or Java subprogram
EXPLAIN PLAN - explain access path to data
LOCK TABLE - control concurrency

# Data types of MySQL:

### Exact Numeric Data Types: 
ext data , some for numbers & some for date & time.

Text data type:-

1)Char()

2)VarChar()

3)TinyText()

4)Text()

5)MediumText()

6)LongText()

7)Binary()

Numeric data type:-

1)Bit

2)Int

3)TinyInt

4)SmallInt

5)MediumInt

6)BigInt

7)Decimal(m,d)

8)Float(p)

Date/Time data type:-

1)Date

2)Time

3)TimeStamp

4)Year