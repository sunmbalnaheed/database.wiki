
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
DATA TYPE         FROM                                TO 
Bigint           -9,223,372,036,854,775,808           9,223,372,036,854,775,807 
Int              -2,147,483,648                        2,147,483,647 
Smallint          -32,768                              32,767 
Tinyint           0                                    255 
Bit 0 1 
Decimal          -10^38                               +1 10^38 -1 
Numeric          -10^38                                +1 10^38 -1 
Money             -922,337,203,685,477.5808             +922,337,203,685,477.5807 
Smallmoney        -214,748.3648                       +214,748.3647 
Approximate Numeric Data Types: 
DATA TYPE FROM TO 
Float -1.79E + 308 1.79E + 308 
Real -3.40E + 38 3.40E + 38 
CHAPTER 5 
TUTORIALS POINT Simply Easy Learning    
Date and Time Data Types: 
DATA TYPE FROM TO 
Datetime Jan 1, 1753 Dec 31, 9999 
Smalldatetime Jan 1, 1900 Jun 6, 2079 
Date Stores a date like June 30, 1991 
Time Stores a time of day like 12:30 P.M. 
Note: Here, datetime has 3.33 milliseconds accuracy where as smalldatetime has 1 minute accuracy. Character Strings Data Types: 
DATA TYPE FROM TO 
Char Char 
Maximum length of 8,000 characters.( Fixed length non-Unicode characters) 
Varchar Varchar Maximum of 8,000 characters.(Variable-length non-Unicode data). 
varchar(max) varchar(max) 
Maximum length of 231characters, Variable-length non-Unicode data (SQL Server 2005 only). 
Text text 
Variable-length non-Unicode data with a maximum length of 2,147,483,647 characters. 
Unicode Character Strings Data Types: 
DATA TYPE Description 
Nchar Maximum length of 4,000 characters.( Fixed length Unicode) 
Nvarchar Maximum length of 4,000 characters.(Variable length Unicode) 
nvarchar(max) 
Maximum length of 231characters (SQL Server 2005 only).( Variable length Unicode) 
Ntext Maximum length of 1,073,741,823 characters. ( Variable length Unicode ) 
Binary Data Types: 
DATA TYPE Description 
Binary Maximum length of 8,000 bytes(Fixed-length binary data ) 
Varbinary Maximum length of 8,000 bytes.(Variable length binary data) 
TUTORIALS POINT Simply Easy Learning    
varbinary(max) 
Maximum length of 231 bytes (SQL Server 2005 only). ( Variable length Binary data) 
Image Maximum length of 2,147,483,647 bytes. ( Variable length Binary Data) Misc Data Types: 
DATA TYPE Description 
sql_variant 
Stores values of various SQL Server-supported data types, except text, ntext, and timestamp. 
timestamp 
Stores a database-wide unique number that gets updated every time a row gets updated 
uniqueidentifier Stores a globally unique identifier (GUID) 
xml 
Stores XML data. You can store xml instances in a column or a variable (SQL Server 2005 only). 
cursor Reference to a cursor object 
table Stores a result set for later processing
