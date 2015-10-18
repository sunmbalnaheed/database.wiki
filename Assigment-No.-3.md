# Advantages or disadvantages of Relational or non Relational data base:-
### Advantages of Relational data base:-
1. Ease of use: The revision of any information as tables consisting of rows and columns is much easier to understand .

2. Flexibility: Different tables from which information has to be linked and extracted can be easily manipulated by operators such as project and join to give information in the form in which it is desired.


3. Precision: The usage of relational algebra and relational calculus in the manipulation of he relations between the tables ensures that there is no ambiguity, which may otherwise arise in establishing the linkages in a complicated network type database.

4. Security: Security control and authorization can also be implemented more easily by moving sensitive attributes in a given table into a separate relation with its own authorization controls. If authorization requirement permits, a particular attribute could be joined back with others to enable full information retrieval.

5. Data Independence: Data independence is achieved more easily with normalization structure used in a relational database than in the more complicated tree or network structure.

6. Data Manipulation Language: The possibility of responding to query by means of a language based on relational algebra and relational calculus e.g SQL is easy in the relational database approach. For data organized in other structure the query language either becomes complex or extremely limited in its capabilities.


### Disadvantages of Relational data base:- 

1. Performance: A major constraint and therefore disadvantage in the use of relational database system is machine performance. If the number of tables between which relationships to be established are large and the tables themselves effect the performance in responding to the sql queries.

2. Physical Storage Consumption:With an interactive system, for example an operation like join would depend upon the physical storage also. It is, therefore common in relational databases to tune the databases and in such a case the physical data layout would be chosen so as to give good performance in the most frequently run operations. It therefore would naturally result in the fact that the lays frequently run operations would tend to become even more shared.

3. Slow extraction of meaning from data:  if the data is naturally organized in a hierarchical manner and stored as such, the hierarchical approach may give quick meaning for that data.

### Advantages of Non Relational Database:-

1.  No Fixed Schema : This, if feel is the biggest advantage of NoSQL databases. One doesn't need to know the structure of data before hand as it is with the RDBMS (requires a fixed schema)
2.  Ability to handle big data better : Using Hadoop implementations in conjugation with NoSQL database
3.  Lesser server cost : NoSQL databases use clusters of cheap commodity servers to manage the exploding data and transaction volumes, while RDBMS tends to rely on expensive proprietary servers and storage systems.

### Disadvantages of Non Relational Database:-
