# [Dynamo](https://en.wikipedia.org/wiki/Dynamo_(storage_system))
## Description
`Dynamo is the name given to a set of techniques that when taken together can form a highly available key-value
structured storage system[2] or a distributed data store.[3] It has properties of both databases and distributed hash
tables (DHTs).`
[1]

## Principales
```
- Incremental scalability: Dynamo should be able to scale out one storage host (henceforth, referred to as “node”) at a time, with minimal impact on both operators of the system and the system itself.
- Symmetry: Every node in Dynamo should have the same set of responsibilities as its peers; there should be no distinguished node or nodes that take special roles or extra set of responsibilities.
- Decentralization: An extension of symmetry, the design should favor decentralized peer-to-peer techniques over centralized control.
- Heterogeneity: The system needs to be able to exploit heterogeneity in the infrastructure it runs on. e.g. the work distribution must be proportional to the capabilities of the individual servers. This is essential in adding new nodes with higher capacity without having to upgrade all hosts at once.
```
[1]

## Amazon's Dynamo
### Sacrifice
`[Amazon's Dynamo is] a highly available key-value storage system that some of Amazon’s core services use to provide an
“always-on” experience. To achieve this level of availability, Dynamo sacrifices consistency under certain 
failure scenarios.`[2]

### Adding nodes
`Storage nodes can be added and removed from Dynamo without requiring any manual partitioning or redistribution.`[2]

### Write available
`An important design consideration is to decide when to perform
the process of resolving update conflicts, i.e., whether conflicts
should be resolved during reads or writes. Many traditional data
stores execute conflict resolution during writes and keep the read
complexity simple. In such systems, writes may be rejected if
the data store cannot reach all (or a majority of) the replicas at a
given time. On the other hand, Dynamo targets the design space
of an “always writeable” data store (i.e., a data store that is highly
available for writes).` [2]

## Sources
1. https://en.wikipedia.org/wiki/Dynamo_(storage_system)
2. http://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
3. http://dl.acm.org/citation.cfm?doid=1294261.1294281
