====

Sirius is not a standalone application, so application deployment depends on the application using the library.  This
could be a war running in a servlet container, a runnable jar, or maybe even a script.  That said, certain requirements
need to be met for Sirius to run.

####System Requirements

- Java 6+ / JVM application using the Sirius library (see [[Getting started with Sirius]])
- Enough RAM for the implemented in-memory backend
- Enough RAM for [[Live-Compaction]] if enabled
- Enough disk space for the transaction logs
- Akka ports are open between nodes (2552 by default)
- [Cluster config](Configuring-Sirius#wiki-cluster-configuration) file is the same across all nodes

####Standard Setup

After writing a Sirius application, the application will be deployed to one or more machines.  A standard setup will
have each application participate in consensus by adding their akka endpoint to the
[cluster config](Configuring-Sirius#wiki-cluster-configuration) file which is shared across all applications.

For write operations, a consensus (simple majority) is required across the cluster; so deploying across an even number
of machines makes little sense. For instance, assuming you have 4 nodes, 3 healthy nodes are required for consensus,
so only one can go down before write operations begin to fail.  So to maintain the same fault tolerance,
3 nodes should be used instead (2 needed for consensus, one can go down).

In the interest of write throughput, consensus clusters are often set up with 3, 5 or 7 nodes.

####Fast Follower Setup

Not all Sirius nodes have to participate in consensus. If a nodes references a cluster config
where its endpoint is not present, it effectively turns off its ordering subsystem.  With this configuration, the node will not participate in ordering consensus, but it will still synchronize itself to a
randomly selected node in the cluster config, "following" nodes in the ingest cluster. These nodes will not accept writes, and should be considered read-only, but will stay nearly up-to-date, and will not affect write throughput in the same way that adding nodes to the consensus cluster would.

Additionally, while they will not participate in consensus, follower nodes *will* serve catchup requests to other nodes. Given this, it is possible to set up interesting (and large) follower topologies, based on a small ingest-only cluster.

####Maintenance
TODO:backup uberstore, jmx monitoring, etc.

####Hints and Tricks
- Adding New Nodes - New nodes can be added during runtime by simply adding their endpoint to the
[cluster config](Configuring-Sirius#wiki-cluster-configuration) file.  The file is polled periodically, which can be set
with `SiriusConfiguration.MEMBERSHIP_CHECK_INTERVAL`.  The default is 30 seconds.

- Catchup - A new node will not be online until all data has been ingested.  In order to avoid consensus issues, it
might be better to start it as a follower node and then add it to the cluster after catch up.  One could also copy the
UberStore to the new node and then fire it up.  These methods could also be applied to a node that has been down for a
long time.
