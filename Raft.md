# [Raft](https://raft.github.io/) research

## [Basic definition](https://en.wikipedia.org/wiki/Raft_(computer_science))
Raft achieves consensus via an elected leader. A server in a raft cluster is either a leader, a candidate, or a follower. The leader is responsible for log replication to the followers. It regularly informs the followers of its existence by sending a heartbeat message. Each follower has a timeout (typically between 150 and 300 ms) in which it expects the heartbeat from the leader. The timeout is reset on receiving the heartbeat. If no heartbeat is received the follower changes its status to candidate and starts a new leader election.

## Sources
- https://raft.github.io/
- https://en.wikipedia.org/wiki/Raft_(computer_science)
- http://thesecretlivesofdata.com/raft/