# [Raft](https://raft.github.io/)

## [Basic definition](https://en.wikipedia.org/wiki/Raft_(computer_science))
Raft achieves consensus via an elected leader. A server in a raft cluster is either a leader, a candidate, or a follower. The leader is responsible for log replication to the followers. It regularly informs the followers of its existence by sending a heartbeat message. Each follower has a timeout (typically between 150 and 300 ms) in which it expects the heartbeat from the leader. The timeout is reset on receiving the heartbeat. If no heartbeat is received the follower changes its status to candidate and starts a new leader election.

## [Followers](https://raft.github.io/raft.pdf)
Only the elected leader can receive requests from a client. When a follower receives one, it should redirect it to the leader. Followers are passive: they issues no requests on their own but simply respond to requests from leaders and candidates.

## [Client interactions](https://raft.github.io/raft.pdf)
The clients needs to directly communicate with the leader. When a client connects to the cluster, it connects to a random server. If it's not the leader, it will be redirected to the last known leader.

**Question** : Since only the leader can manage requests, does it greatly reduces the throughput that the cluster can handle?  

## Sources
- https://raft.github.io/
- https://en.wikipedia.org/wiki/Raft_(computer_science)
- http://thesecretlivesofdata.com/raft/
- https://raft.github.io/raft.pdf