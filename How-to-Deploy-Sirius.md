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

To maintain decent throughput, consensus clusters should have 3, 5 or 7 nodes.

####Follow the Leader

Not all Sirius nodes have to participate in consensus.  You can have follower nodes that reference a cluster config
where their endpoint is not present.  In these situations, the follower node will periodically update itself by
comparing itself to a randomly selected node in the cluster config.  If the nodes are not in sync, the follower node
will update itself by retrieving the out of sync data from the consensus node.  Clients cannot write to follower nodes.
You can have as many follower nodes as you need with marginal impact on the system.

####Maintenance
TODO:backup uberstore, jmx monitoring, etc.

####Hints and Tricks
- Adding new nodes - New nodes can be added during runtime by simply adding their endpoint to the
[cluster config](Configuring-Sirius#wiki-cluster-configuration) file.  The file is polled periodically, which can be set
with `SiriusConfiguration.MEMBERSHIP_CHECK_INTERVAL`.  The default is 30 seconds.

- Catch Up - A new node will not be online until all data has been ingested.  In order to avoid consensus issues, it
might be better to start it as a follower node and then add it to the cluster after catch up.  One could also scp the
UberStore to the new node and then fire it up.  These methods could also be applied to a node that has been down for a
long time.
