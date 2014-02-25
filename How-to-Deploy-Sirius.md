====
####System Requirements
- Java 6+ / JVM application using the Sirius library (see [[Getting started with Sirius]])
- Enough RAM for the implemented in-memory backend
- Enough disk space for the transaction logs
- Akka ports are open between nodes (2552 by default)
- Cluster config file is the same across all nodes

####Standard Setup
TODO:all nodes are in cluster, optimal node count, failure details

####Follow the Leader
TODO:using follower nodes

####Maintenance
TODO:backup uberstore, jmx monitoring, etc.

####Hints and Tricks
TODO:adding new nodes against a system with a lot of data, firewalls, nodes down for a long time, adding nodes during
runtime, etc.