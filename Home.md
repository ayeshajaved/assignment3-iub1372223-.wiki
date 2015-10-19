Welcome to the assignment3-iub1372223- wiki!
ASSIGNMENT NO: 3
Relational  Database  and  Non Relational Database
Advantages and Disadvantages of no-SQL & SQl
[My SQL  (Relational) and Mongo DB (Non-Relational / No SQL)]
Relational  Database  and  Non Relational Database
Relational databases have a mathematical basis (set theory, relational                 theory), which are distilled into SQL == Structured Query Language.
No-SQL’s many forms (e.g. document-based, graph-based, object-based, key-value store, etc.) may or may not be based on a single underpinning mathematical theory. As S. Lott has correctly pointed out, hierarchical data stores do indeed have a mathematical basis. The same might be said for graph databases.
  Data Representation:
  MySQL represents data in tables and rows.

 MongoDB represents data as collections of JSON documents.
Relationships:
MySQL and relational databases in general is the almighty JOIN operation. This allows you to perform queries across multiple tables.

MongoDB does not support joins, but it does multi-dimensional data types such as arrays and even other documents. Placing one document inside another is referred to as embedding. For example, if you were to create a blog using MySQL, you would have a table for posts and a table for comments. In MongoDB you might have a single collection of posts, and an array of comments within each post.
Transactions:
Another great thing about MySQL is its support for atomic transactions. The ability to contain multiple operations within a transaction and roll back the whole thing as if it were a single operation.

MongoDB does not support transactions, but single operations are atomic.
When should you use MySQL?
If your data structure fits nicely into tables and rows, MySQL will offer you robust and easy interaction with your data. If it's performance that is your concern, there is a good chance you don't really need MongoDB. Most likely, you just need to index your data properly. If you require SQL or transactions, you'll have to stick with MySQL.

When should you use MongoDB?
If your data seems complex to model in a relational database system, or if you find yourself de-normalizing your database schema or coding around performance issues you should consider using MongoDB. If you find yourself trying to store serialized arrays or JSON objects, that's a good sign that you are better off MongoDB. If you can't pre-define your schema or you want to store records in the same collection that have different fields, that's another good reason.
Advantages and Disadvantages of  SQl & no-SQL:
SQL:
Advantages:
1. Ease of use: The revision of any information as tables consisting of rows and columns is much easier to understand .

2. Flexibility: Different tables from which information has to be linked and extracted can be easily manipulated by operators such as project and join to give information in the form in which it is desired. 
3. Precision: The usage of relational algebra and relational calculus in the manipulation of the relations between the tables ensures that there is no ambiguity, which may otherwise arise in establishing the linkages in a complicated network type database.
Security: Security control and authorization can also be implemented more easily    by moving sensitive attributes in a given table into a separate relation with its own authorization controls. If authorization requirement permits, a particular attribute could be joined back with others to enable full information retrieval.

 Data Independence: Data independence is achieved more easily with normalization structure used in a relational database than in the more complicated tree or network structure.

 Data Manipulation Language: The possibility of responding to query by means of a language based on relational algebra and relational calculus e.g SQL is easy in the relational database approach. For data organized in other structure the query language either becomes complex or extremely limited in its capabilities.

Disadvantages :

Performance: A major constraint and therefore disadvantage in the use of relational database system is machine performance. If the number of tables between which relationships to be established are large and the tables themselves effect the performance in responding to the sql queries.




2. Physical Storage Consumption:With an interactive system, for example an operation like join would depend upon the physical storage also. It is, therefore common in relational databases to tune the databases and in such a case the physical data layout would be chosen so as to give good performance in the most frequently run operations. It therefore would naturally result in the fact that the lays frequently run operations would tend to become even more shared.

No-SQL:

Advantages of Mongo-db OR no-SQl:
MongoDB enables horizontal scalability by using a technique called sharding. Sharding distributes the data across physical partitions to overcome the hardware limitations. The data is automatically balanced in the clusters.

It supports replica sets; in other words, a failover mechanism is automatically handled. If the primary server goes down, the secondary server becomes the primary automatically, without any human intervention.

It supports the common authentication mechanisms, such as LDAP, AD, and certificates. Users can connect to MongoDB over SSL and the data can be encrypted.
Disadvantages of  Mono-db  OR  no-SQL:
(1)  mongodb does not support transactional operations: 
Affairs demanding system (banking system) certainly can not use it. 
(2)  MongoDB space is too large:
the pre-allocation of space: To avoid the formation of too much hard disk fragmentation, MongoDB every time the lack of space application will generate a chunk of hard disk space, and the amount of the application from the 64M, 128M, 256M as exponentially until 2G Maximum single file size. With the increase in the amount of data in its data directory, you can see the file of these the block generating capacity constantly increasing.
 2, the space occupied by the field name: In order to maintain the structural information within each record is used to query mongodb need to key-value of each field are stored as BSON value domain relative to the key field is not large, such as storage of numerical data, the overhead of the data is the largest. One way to reduce the space occupied by the field names as far as possible to take short, so that the space is small, but which requires as a trade-off in the the legibility space occupied. I have suggested that the author field masterpiece a Index, each field name with a byte, so do not worry Field Natori long. But the author's concerns are not unreasonable, such an index requires each query results, the index value with the original value of a replacement, and then sent to the client, this replacement is very time-consuming. Realization now be considered to take space in exchange for time.
3, delete the record does not free up space: It's easy to understand, record deletion of data in order to avoid large-scale move, do not delete the original recording space, simply mark the "Delete" button, the future can be reused.
4, can be run on a regular basis db.repairDatabase () to sort the records, but this process will be slow

 (3)MongoDB not as MySQL mature maintenance tool for development and IT operations are noteworthy:




Reference http://www.mongodb.com
 







