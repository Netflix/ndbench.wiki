NDBench has been widely used inside Netflix. In the following sections, we talk about some use cases in which NDBench has proven to be a useful tool.


## Benchmarking Tool

A couple of months ago, we finished the Cassandra migration from version 2.0 to 2.1. Prior to starting the process, it was imperative for us to understand the performance gains that we would achieve, as well as the performance hit we would incur during the rolling upgrade of our Cassandra instances. The figures below illustrate  the p99 and p95 read latency differences using NDBench. In the first, we highlight the differences between Cassandra 2.0 (blue line) vs 2.1 (brown line).

![Cassandra-migration](https://cloud.githubusercontent.com/assets/4562887/20362063/f8601050-abee-11e6-8b84-f7d0203098c4.png)

Last year, we also migrated all our Cassandra instances from the older Red Hat 5.10 OS to Ubuntu 14.04 (Trusty Tahr). We used NDBench to measure performance under the newer operating system. In the following figure, we showcase the three phases of the migration process by using NDBench’s long-running benchmark capability. We used rolling terminations of the Cassandra instances to update the AMIs with the new OS, and NDBench to verify that there would be no client-side impact during the migration. NDBench also allowed us to validate that the performance of the new OS was better after the migration.


![RedHat to Ubuntu upgrade](https://cloud.githubusercontent.com/assets/4562887/20362099/1f91cf60-abef-11e6-9724-681dacf99253.png)
