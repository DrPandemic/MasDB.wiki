# [Gossip Protocol](https://en.wikipedia.org/wiki/Gossip_protocol) research

The term epidemic protocol is sometimes used as a synonym for a gossip protocol, because gossip spreads information in a manner similar to the spread of a virus in a biological community.

Computer systems typically implement this type of protocol with a form of random "peer selection": with a given frequency, each machine picks another machine at random and shares any hot rumors.

## Gossip protocol types
It is useful to distinguish three prevailing styles of gossip protocol:[2]

### Dissemination protocols (or rumor-mongering protocols).
These use gossip to spread information; they basically work by flooding agents in the network, but in a manner that produces bounded worst-case loads.
Event dissemination protocols use gossip to carry out multicasts. They report events, but the gossip occurs periodically and events don’t actually trigger the gossip. One concern here is the potentially high latency from when the event occurs until it is delivered.

### Anti-entropy protocols
for repairing replicated data, which operate by comparing replicas and reconciling differences.

### Protocols that compute aggregates.
These compute a network-wide aggregate by sampling information at the nodes in the network and combining the values to arrive at a system-wide value – the largest value for some measurement nodes are making, smallest, etc.

## Spreading information in a large network
The term **convergently consistent** is sometimes used to describe protocols that achieve exponentially rapid spread of information. For this purpose, a protocol must propagate any new information to all nodes that will be affected by the information within time logarithmic in the size of the system (the "mixing time" must be logarithmic in system size).

## Sources
- https://en.wikipedia.org/wiki/Gossip_protocol