# [CAP Theorem](https://en.wikipedia.org/wiki/CAP_theorem)

## [Definition](https://en.wikipedia.org/wiki/CAP_theorem)
In theoretical computer science, the CAP theorem, also named Brewer's theorem after computer scientist Eric Brewer, states that it is impossible for a distributed computer system to simultaneously provide more than two out of three of the following guarantees

## [The three guarantees](https://en.wikipedia.org/wiki/CAP_theorem)
### Consistence
Every read receives the most recent write or an error. Note that this definition consistency is different from the one in ACID databases.

### Availability
Every request receives a (non-error) response – without guarantee that it contains the most recent write	

### Partition tolerance
The system continues to operate despite an arbitrary number of messages being dropped (or delayed) by the network between nodes

## [Network failure](http://robertgreiner.com/2014/08/cap-theorem-revisited/)
Networks and parts of networks go down frequently and unexpectedly. Network failures happen to your system and you don’t get to choose when they occur.

Given that networks aren’t completely reliable, you must tolerate partitions in a distributed system, period. Fortunately, though, you get to choose what to do when a partition does occur. According to the CAP theorem, this means we are left with two options: Consistency and Availability.

## [Choices](https://en.wikipedia.org/wiki/CAP_theorem)
When choosing consistency over availability, the system will return an error or a time out if particular information cannot be guaranteed to be up to date due to network partitioning.

When choosing availability over consistency, the system will always process the query and try to return the most recent available version of the information, even if it cannot guarantee it is up to date due to network partitioning.

## [PACELC](https://en.wikipedia.org/wiki/PACELC_theorem)
PACELC is an extension of the CAP theorem. It states that when the system is working normally, you also have to decide if the system will have low (l)antency or (c)onsistency.

`However, there are some interesting counterexamples where the C’s of PACELC are not correlated. One such example is PNUTS, which is PC/EL in PACELC. In normal operation they give up consistency for latency; however, upon a partition they don’t give up any additional consistency (rather they give up availability).` [5]

## Sources
1. https://en.wikipedia.org/wiki/CAP_theorem
2. http://delivery.acm.org/10.1145/570000/564601/p51-gilbert.pdf?ip=132.210.225.64&id=564601&acc=ACTIVE%20SERVICE&key=FD0067F557510FFB%2EE0C10393467FAF7D%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35&CFID=893486103&CFTOKEN=55328618&__acm__=1485440144_7e3e91fe37a70e9508835e952791a525
3. http://robertgreiner.com/2014/08/cap-theorem-revisited/
4. https://en.wikipedia.org/wiki/PACELC_theorem
5. http://dbmsmusings.blogspot.ca/2010/04/problems-with-cap-and-yahoos-little.html