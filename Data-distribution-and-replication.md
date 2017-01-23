# Data distribution and replication
## Out dated value detection
If it is detected that some of the nodes responded with an out-of-date value, Cassandra will return the most recent value to the client. After returning the most recent value, Cassandra performs a read repair in the background to update the stale values.

## Hash
The data is distributed according to a hash based on the primary key.

[Further reading](https://blog.imaginea.com/consistent-hashing-in-cassandra/)

### [Consistent hashing](http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architectureDataDistributeHashing_c.html)
Consistent hashing allows distributing data across a cluster which minimizes reorganization when nodes are added or removed. Consistent hashing partitions data based on the partition key.

Cassandra assigns a hash value to each partition key. The data is then placed in nodes responsible for this hash.

## Virtual nodes
- You no longer have to calculate and assign tokens to each node.
- Rebalancing a cluster is no longer necessary when adding or removing nodes. When a node joins the cluster, it assumes responsibility for an even portion of data from the other nodes in the cluster. If a node fails, the load is spread evenly across other nodes in the cluster.
- Rebuilding a dead node is faster because it involves every other node in the cluster.
- Improves the use of heterogeneous machines in a cluster. You can assign a proportional number of vnodes to smaller and larger machines.

![](http://www.datastax.com/wp-content/uploads/2012/10/VNodes1.png)

Source : http://www.datastax.com/

[Further reading](http://www.datastax.com/dev/blog/virtual-nodes-in-cassandra-1-2)

## [Partitioners](http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architecturePartitionerAbout_c.html)
A partitioner determines how data is distributed across the nodes in the cluster (including replicas). Basically, a partitioner is a function for deriving a token representing a row from its partion key, typically by hashing. Each row of data is then distributed across the cluster by the value of the token.

Cassandra offers the following partitioners:

- Murmur3Partitioner (default): uniformly distributes data across the cluster based on MurmurHash hash values.
- RandomPartitioner: uniformly distributes data across the cluster based on MD5 hash values.
- ByteOrderedPartitioner: keeps an ordered distribution of data lexically by key bytes

### [MurmurHash](https://sites.google.com/site/murmurhash/)
According to the author, Murmur is
- Extremely simple - compiles down to ~52 instructions on x86.
- Excellent distribution - Passes chi-squared tests for practically all keysets & bucket sizes.
- Excellent avalanche behavior - Maximum bias is under 0.5%.
- Excellent collision resistance - Passes Bob Jenkin's frog.c torture-test. No collisions possible for 4-byte keys, no small (1- to 7-bit) differentials.
- Excellent performance

[Erlang wrapper](https://github.com/thekvs/erlang-murmurhash)

## [Replication](http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architectureDataDistributeReplication_c.html)
Two replication strategies are available:
- SimpleStrategy: Use for a single data center only. If you ever intend more than one data center, use the NetworkTopologyStrategy.
- NetworkTopologyStrategy: Highly recommended for most deployments because it is much easier to expand to multiple data centers when required by future expansion.

## Sources
- http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architectureDataDistributeAbout_c.html
- https://www.tutorialspoint.com/cassandra/
- http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architectureDataDistributeHashing_c.html
- http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architecturePartitionerAbout_c.html
- https://sites.google.com/site/murmurhash/
- http://docs.datastax.com/en/archived/cassandra/2.0/cassandra/architecture/architectureDataDistributeReplication_c.html)