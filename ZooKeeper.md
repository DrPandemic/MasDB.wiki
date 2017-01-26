# [ZooKeeper](https://en.wikipedia.org/wiki/Apache_ZooKeeper)

It is essentially a distributed hierarchical key-value store, which is used to provide a distributed configuration service, synchronization service, and naming registry for large distributed systems.

ZooKeeper's architecture supports high availability through redundant services. The clients can thus ask another ZooKeeper leader if the first fails to answer. 

Each server can respond to a read request without asking to the other servers since it has a complete copy of the data.

## Sources
- https://en.wikipedia.org/wiki/Apache_ZooKeeper
- http://static.cs.brown.edu/courses/csci2270/archives/2012/papers/replication/hunt.pdf