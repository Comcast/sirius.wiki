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
[cluster config](Configuring-Sirius#wiki-cluster-configuration) file that is shared across all applications.  Consensus
requires a majority, so deploying across an even number of machines makes little sense.  If you are clustering Sirius, a
decent node count is somewhere around 3 to 7.  Node counts after 7 generally lead to enough throughput
degradation that it is not worth it.  The more nodes you have the more fault tolerant Sirius is.  For instance, if you
have 3 nodes, to maintain consensus for write operations, no more than 1 node can go down.  If you have 7 nodes, then no
more than 3 nodes can go down while still maintaining consensus.

####Follow the Leader

Not all Sirius nodes have to participate in consensus.  You can have nodes that use a cluster config where their
endpoint is not represented.  In these situations, the node will periodically read data from the cluster in the cluster
file, but will not be able to participate in write operations.

####Maintenance
TODO:backup uberstore, jmx monitoring, etc.

####Hints and Tricks
- Adding new nodes - New nodes can be added during runtime by simply adding their endpoint to the
[cluster config](Configuring-Sirius#wiki-cluster-configuration) file.  The file is polled periodically, which can be set
with `SiriusConfiguration.MEMBERSHIP_CHECK_INTERVAL`.  The default is 30 seconds.

- Catch Up - A new node will not be online until all data has been ingested.  In order to avoid consensus issues, it
could be better to start it as a follower node and then add it to the cluster.  One could also scp the UberStore to the
new node and then fire it up.  These methods could also be applied to a node that has been down for a long time.
