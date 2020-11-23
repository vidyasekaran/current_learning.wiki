
Resources stored local : D:\Udemy_Cassandra

Cassandra Architecture

Replication is must for HA

Replication Factor (how much copies would be there )  + Replication Strategy (decides which all nodes carry those copies) 

**SimpleStrategy**

2 replication strategy - SimpleStrategy, Notework
CREATE KEYSPACE FirstKeySpace WITH replication ={'class':'SimpleStrategy', 'replication_factor':'3'};

If replication factor = 3 the coordinator node - figures out primary node and 2 nodes. It figures out primary node by derive a token key based on partition value and figure out primary node which is 3, the consequtive nodes 
4 and 5 is found. Suppose  we have 6 nodes and node 6 is the coordinator node, coordinator
would then send request to store data to nodes 3,4,5

**NetworkTopologyStrategy**

If replication factor = 3 the coordinator node - figures out primary node and 2 nodes. It figures out primary node by derive a token key based on partition value and figure out primary node which is 3, the consequtive nodes 
4 and 5 is found.

suppose  we have 6 nodes and node 6 is the coordinator node, coordinator
would then send request to store data to nodes 3,4,5


NetworkTopologyStrategy - used in multiple data centers

USA and EU are data centers


CREATE KEYSPACE FirstKeySpace WITH replication ={'class':'NetworkTopologyStrategy','USA':'3','EU':'2', 'replication_factor':'3'};

2 coordinators ie USA and EU will together create 3 and 2  primary 
and replica nodes in each datacenters


# Tunable Consistency

 Increase or decrese consistency
 trade off b/w consistency and performance
 configure consistency for read and write separately.

write cons

number of replicas on which write must succed before returning sucess to client.

types : one, all, quoram, local quoram

read consistency

number of replicas to check for consistency b4 return data to client
 types : one, all, quoram, local quoram

functions differrent from write..

one - coordinator thru snitch find fastest route between nodes and send request to fastest node get response and send to client.
all -

**Gossip protocol **: 

Nodes gossips with each other every second to share state info about each other.

**Accural failure detection model **

If one nodes doesnot respond it marks suspicion level to that node


# How Write works in a single machine in a cluster

Write  ----> commit logs  --> memtable  --> SSTables

commit log

disk file
crash recovery
one commit log per node


memtable 
in memory ds
one memtable per table

SSTables 

Disk File
immutable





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

