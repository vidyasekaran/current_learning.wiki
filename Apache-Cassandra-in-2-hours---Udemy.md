
Resources stored local : D:\Udemy_Cassandra

Cassandra Architecture



Cassandra  Data Modeling et all
https://cassandra.apache.org/doc/latest/data_modeling/intro.html

**Comparing with Relational Data Model**

Relational databases store data in tables that have relations with other tables using foreign keys. A relational database’s approach to data modeling is table-centric. Queries must use table joins to get data from multiple tables that have a relation between them. Apache Cassandra does not have the concept of foreign keys or relational integrity. **Apache Cassandra’s data model is based around designing efficient queries; queries that don’t involve multiple tables. Relational databases normalize data to avoid duplication.** Apache Cassandra in contrast de-normalizes data by duplicating data in multiple tables for a query-centric data model. If a Cassandra data model cannot fully integrate the complexity of relationships between the different entities for a particular query, client-side joins in application code may be used.


Antipatterns

dont use Queue like design wont work - consume and delete -- whenever you delete record it is not deleted straingt only when its Time to live is expired
it gets deleted.

Too many updates and deletes dont do - 
changing schema frequently dont do.
collection for larget objects - collection map, list size to be in mbs upto  2 GB
wide partitions - size 100 mb
column  - blob/text - recommended size < 1 MB if size big store it in HDFS or S3 and refer it from cassandra table column.
select without  partition key not allowed as it end up with full table query.
too many tables in cluster is bad - number of tables per cluster should be less than 200
Networktopology in production is preferred.



Cassandra data model

Dont model the DB like you do in RDBMS in Cassandra do the Query first design - know access pattern in advance.
No Joins - you need to have data in 1 table where duplication is ok.
Uniform Distribution of data - make sure partition is not very big - no wide partition - partition size to be between 10mb and 200mb and not
more than that.

