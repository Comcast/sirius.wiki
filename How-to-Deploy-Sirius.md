====
####System Requirements
- Java 6+ / JVM application using the Sirius library (see [[Getting started with Sirius]])
- Enough RAM for the implemented in-memory backend
- Enough RAM for [[Live-Compaction]] if enabled
- Enough disk space for the transaction logs
- Akka ports are open between nodes (2552 by default)
- [Cluster config](Configuring-Sirius#wiki-cluster-configuration) file is the same across all nodes

####Standard Setup

After writing a Sirius application, the application will be deployed to one or more machines.  A standard setup will
have each application participate in consensus by having their akka endpoint in the
[Cluster config](Configuring-Sirius#wiki-cluster-configuration) file that is shared across all applications.  Consensus
requires a majority, so deploying across an even number of machines makes little sense.  If you are clustering Sirius, a
decent node count is somewhere around 3 to 7.  Node counts after 7 generally lead to enough throughput
degradation taht it is not worth it.  The more nodes you have the more fault tolerant Sirius is.  For instance, if you
have 3 nodes, to maintain consensus for write operations, no more than 1 node can go down.  If you have 7 nodes, then no
more than 3 nodes can go down while still maintaining consensus.

####Follow the Leader
TODO:using follower nodes

####Maintenance
TODO:backup uberstore, jmx monitoring, etc.

####Hints and Tricks
TODO:adding new nodes against a system with a lot of data, firewalls, nodes down for a long time, adding nodes during
runtime, etc.