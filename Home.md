Maintainer: <*@cerner.com>

== DC/OS - Clouddriver Concepts

Clouddriver has a set of interfaces. The idea is to map DC/OS concepts onto this model to get maximum support when plugging into the rest of Spinnaker.
The following table covers this. To consume the table, remember that DC/OS Stacks map 1-to-1 with Spinnaker server groups.

.Clouddriver/DC/OS relationships
[cols="2,2a,5a"]
|===
| Spinnaker object | Details | DC/OS object

|`Account`
|contains:

* DC/OS account details (username, password, url, etc)

|DC/OS account

|`Project`
|contains:

* 0..N Applications

|A logical grouping for categorization and dashboard purposes.

|`Application`
|contains:

* 0..N `Cluster`
* 1..N `Account`

|A logical grouping of tiers that together form an application. For example you could create an application
with a Openstack cluster, an AWS cluster, and a GCE cluster. Each cluster is comprised of server groups.
NOTE: There is nothing DC/OS specific about an application.

|`Cluster`
|contains:

* 0..N `ServerGroup`
* 1 `Account`

|A cluster is an aggregation of server groups grouped together by account. For example, you could create
a cluster with a Redis server group, a JVM server group, and a Cassandra server group.
NOTE: There is nothing DC/OS specific about a cluster.

|`ServerGroup`
|contains:

* 1..N `Instance`
* 0..1 `LoadBalancer`
* 1 `Region`
* 1 `Account`

|The basic unit of work.

|`LoadBalancer`
|contains:

* DC/OS load balancer pool definition

|Placeholder

|`Instance`
|is associated with:

* 1 `ServerGroup`

|Number of scaled instances of an app. These are created automatically
when a server group is created.

|`Region`
|contains:

* Region name

|The region in which the instances of this server group are known to exist.
Similar to Kubernetes, region is treated as a namespace rather than actual
region since the regional concept is not really a first-class concept in DC/OS.


