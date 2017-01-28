# Sloppy Quorum
## Description
`All read and write operations are performed on the first N healthy nodes from the preference list, which may not always
be the first N nodes encountered while walking the consistent hashing ring.`[3]

## Example
`Consider the example of Dynamo configuration given in Figure 2
with N=3. In this example, if node A is temporarily down or
unreachable during a write operation then a replica that would
normally have lived on A will now be sent to node D. This is done
to maintain the desired availability and durability guarantees. The
replica sent to D will have a hint in its metadata that suggests
which node was the intended recipient of the replica (in this case
A). Nodes that receive hinted replicas will keep them in a
separate local database that is scanned periodically. Upon
detecting that A has recovered, D will attempt to deliver the
replica to A. Once the transfer succeeds, D may delete the object
from its local store without decreasing the total number of replicas
in the system.`[3]

Where `N` is the replication factor. With a replication factor of 3, the data needs to be on at least 3 nodes. By using,
the sloppy quorum, where are still able to keep `N=3` even without one the the node.

## R + W > N
- R: Number of nodes queried for a read
- W: Number of nodes queried for a write
- N: Replication factor

```
More specifically, values for N, W and R can be tuned in order to:
Achieve high write availability by setting: W < N
Achieve high read availability by setting: R < N
Achieve full consistency by setting: W + R > N
```
[1]

### Not fully consistent
`For example, if N equals three in a cluster of five nodes (A, B, C, D, and E) and nodes A, B, and C are the top three
preferred nodes, then minus any error conditions writes will be made to nodes A, B, and C. But if B and C were not 
available for a write, then a system using a sloppy quorum would write to D and E instead. If this were to happen, then 
even if the write quorum (W) was 3 and the read quorum (R) was 2, making R+W>N, a read immediately following this write 
could return data from B and C, which would be inconsistent because only A, D, and E would have the latest value.`[2]

The data is eventually consistent but not fully consistent. With `R+W>N` and a sloppy qorum, it's possible to read stale
data.

## Sources
1. http://sbtourist.blogspot.ca/2009/11/eventual-consistency-by-example.html
2. https://jimdowney.net/2012/03/05/be-careful-with-sloppy-quorums/
3. http://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
