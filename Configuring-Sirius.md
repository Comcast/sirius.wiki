====

Sirius requires a
[SiriusConfiguration](../blob/master/src/main/scala/com/comcast/xfinity/sirius/api/SiriusConfiguration.scala) instance
and a cluster config file for configuration.  For details on how these configurations are used in a Sirius application,
see [[Getting started with Sirius]].  Configuration is discussed below.

####Common SiriusConfiguration Options
For a full list of configuration options, see the
[SiriusConfiguration](../blob/master/src/main/scala/com/comcast/xfinity/sirius/api/SiriusConfiguration.scala) source
code (TODO: make this a link to the scala doc when available).  The most common
[SiriusConfiguration](../blob/master/src/main/scala/com/comcast/xfinity/sirius/api/SiriusConfiguration.scala) are listed
below.

- *sirius.akka.host (SiriusConfiguration.HOST())* - specifies the akka host name that the application listens to for
messages. The host name must match the host name specified in the cluster config.
- *sirius.akka.port (SiriusConfiguration.PORT())* - specifies the akka port that that the application listens to for
messages.
- *sirius.uberstore.dir (SiriusConfiguration.LOG_LOCATION())* - specifies the directory to store the transaction logs
- *sirius.membership.config-path (SiriusConfiguration.CLUSTER_CONFIG())* - specifies the path to the cluster config
file

####Cluster Config



