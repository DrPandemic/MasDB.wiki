# [Cassandra](http://cassandra.apache.org/)

## Influences
Its distribution design is based on Amazon’s Dynamo and its data model on Google’s Bigtable.

Cassandra implements a Dynamo-style replication model with no single point of failure, but adds a more powerful “column 
family” data model.

Further reading [[Dynamo|Dynamo]].

## Features
- Elastic scalability - Cassandra is highly scalable; it allows to add more hardware.
- Always on architecture - Cassandra has no single point of failure and it is continuously available.
- Fast linear-scale performance - Cassandra is linearly scalable, i.e., it increases your throughput as you increase the
number of nodes in the cluster.
- Flexible data storage - Cassandra accommodates all possible data formats including: structured, semi-structured, and
unstructured. It can dynamically accommodate changes to your data structures.
- Easy data distribution - Cassandra provides the flexibility to distribute data where you need by replicating data 
across multiple data centers.
- Transaction support - Cassandra supports properties like Atomicity, Consistency, Isolation, and Durability (ACID).
 -Fast writes - Cassandra was designed to run on cheap commodity hardware. It performs blazingly fast writes and can 
 store hundreds of terabytes of data, without sacrificing the read efficiency.

## Design
- All the nodes in a cluster play the same role. Each node is independent and at the same time interconnected to other
nodes.
- Each node in a cluster can accept read and write requests, regardless of where the data is actually located in the 
cluster.
- When a node goes down, read/write requests can be served from other nodes in the network.
- Clients approach any of the nodes for their read-write operations. That node (coordinator) plays a proxy between the
client and the nodes holding the data.

## [CAP](https://en.wikipedia.org/wiki/CAP_theorem)
According to the CAP theorem, Cassandra would be AP. Consistency is not a primary objective.

[Source](http://www.slideshare.net/DataStax/replication-and-consistency-in-cassandra-what-does-it-all-mean-christopher-bradford-datastax-c-summit-2016)

[[CAP Theorem]]

## Protocol
Cassandra uses the [Gossip Protocol](https://en.wikipedia.org/wiki/Gossip_protocol) in the background to allow the nodes
to communicate with each other and detect any faulty nodes in the cluster.

Further reading [[Gossip Protocol|Gossip]].

## Components of Cassandra
**Node** − It is the place where data is stored.

**Data center** − It is a collection of related nodes.

**Cluster** − A cluster is a component that contains one or more data centers.

**Commit log** − The commit log is a crash-recovery mechanism in Cassandra. Every write operation is written to the
commit log.

**Mem-table** − A mem-table is a memory-resident data structure. After commit log, the data will be written to the 
mem-table. Sometimes, for a single-column family, there will be multiple mem-tables.

**SSTable** − It is a disk file to which the data is flushed from the mem-table when its contents reach a threshold 
value.

[**Bloom filter**](https://en.wikipedia.org/wiki/Bloom_filter) − These are nothing but quick, nondeterministic,
algorithms for testing whether an element is a member of a set. It is a special kind of cache. Bloom filters are 
accessed after every query. False positive matches are possible, but false negatives are not. 

## Write Operations
Every write activity of nodes is captured by the commit logs written in the nodes. Later the data will be captured and 
stored in the mem-table. Whenever the mem-table is full, data will be written into the SStable data file. All writes are
automatically partitioned and replicated throughout the cluster. Cassandra periodically consolidates the SSTables, 
discarding unnecessary data.

## Read Operations
During read operations, Cassandra gets values from the mem-table and checks the bloom filter to find the appropriate SSTable that holds the required data.

## Write is cheap
Writes in Cassandra aren’t free, but they’re awfully cheap. Cassandra is optimized for high write throughput, and almost all writes are equally efficient. If you can perform extra writes to improve the efficiency of your read queries, it’s almost always a good tradeoff. Reads tend to be more expensive and are much more difficult to tune.

Denormalization and duplication of data is a fact of life with Cassandra. Don’t be afraid of it. Disk space is generally the cheapest resource (compared to CPU, memory, disk IOPs, or network), and Cassandra is architected around that fact. In order to get the most efficient reads, you often need to duplicate data.

## Failure
For failure handling, every node contains a replica, and in case of a failure, the replica takes charge.

## Data Model
A column family and a table are the same thing.

### Keyspace
Keyspace is the outermost container for data in Cassandra. The basic attributes of a Keyspace in Cassandra are −

**Replication factor** − It is the number of machines in the cluster that will receive copies of the same data.

**Replica placement strategy** − We have strategies such as simple strategy (rack-aware strategy), old network topology
strategy (rack-aware strategy), and network topology strategy (datacenter-shared strategy).

**Column families** − Keyspace is a container for a list of one or more column families. A column family, in turn, is a 
container of a collection of rows. Each row contains ordered columns. Column families represent the structure of your 
data.

### Column family
Unlike relational tables where a column family’s schema is not fixed, Cassandra does not force individual rows to have 
all the columns.

### Column
A column is the basic data structure of Cassandra with three values, namely key or column name, value, and a time stamp.
Given below is the structure of a column.

### Compared to RDBMS
In Cassandra, although the column families are defined, the columns are not. You can freely add any column to any column
family at any time.

|RDBMS|Cassandra|
|-----|---------|
|RDBMS deals with structured data.	|Cassandra deals with unstructured data.|
|It has a fixed schema.	            |Cassandra has a flexible schema.       |
|In RDBMS, a table is an array of arrays. (ROW x COLUMN)	|In Cassandra, a table is a list of “nested key-value pairs”. (ROW x COLUMN key x COLUMN value)|
|Database is the outermost container that contains data corresponding to an application.	|Keyspace is the outermost container that contains data corresponding to an application.
|Tables are the entities of a database.	|Tables or column families are the entity of a keyspace.|
|Row is an individual record in RDBMS.	|Row is a unit of replication in Cassandra.|
|Column represents the attributes of a relation.	|Column is a unit of storage in Cassandra.|
|RDBMS supports the concepts of foreign keys, joins.	|Relationships are represented using collections.|

## [Data modeling concepts](http://docs.datastax.com/en/cql/3.3/cql/ddl/dataModelingApproach.html)
Data modeling in Cassandra uses a query-driven approach, in which specific queries are the key to organizing the data. Queries are the result of selecting data from a table; schema is the definition of how data in the table is arranged. Cassandra's database design is based on the requirement for fast reads and writes, so the better the schema design, the faster data is written and retrieved.

In contrast, relational databases normalize data based on the tables and relationships designed, and then writes the queries that will be made. Data modeling in relational databases is table-driven, and any relationships between tables are expressed as table joins in queries.

### Denormalization

Data in Cassandra is often arranged as one query per table, and data is repeated among many tables, a process known as **denormalization**.

Application-side joins can be a performance killer. In general, you should analyze your queries that require joins and consider pre-computing and storing the join results in an additional table.

## Sources
- https://www.tutorialspoint.com/cassandra/
- http://www.allthingsdistributed.com/2012/01/amazon-dynamodb.html
- https://en.wikipedia.org/wiki/Bigtable
- http://stackoverflow.com/questions/18824390/whats-the-difference-between-creating-a-table-and-creating-a-columnfamily-in-ca
- http://www.datastax.com/dev/blog/basic-rules-of-cassandra-data-modeling
- http://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureDataDistributeHashing_c.html
- https://blog.imaginea.com/consistent-hashing-in-cassandra/
- http://docs.datastax.com/en/cql/3.3/cql/ddl/dataModelingApproach.html
- https://en.wikipedia.org/wiki/CAP_theorem
- http://www.slideshare.net/DataStax/replication-and-consistency-in-cassandra-what-does-it-all-mean-christopher-bradford-datastax-c-summit-2016