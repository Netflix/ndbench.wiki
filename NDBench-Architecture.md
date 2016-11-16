The following diagram shows the architecture of NDBench. The framework consists of three components:
* **Core**: The workload generator
* **API**: Allowing multiple plugins to be developed against NDBench
* **Web**: The UI and the servlet context listener

We currently provide the following client plugins -- [Datastax Java Driver for C*](https://github.com/datastax/java-driver) (CQL), [Astyanax for C*](https://github.com/Netflix/astyanax) (Thrift), Elasticsearch API, and [Dyno](https://github.com/Netflix/dyno) (Jedis support). Additional plugins can be added, or a user can use dynamic scripts in Groovy to add new workloads. Each driver is just an implementation of the Driver plugin interface. 

NDBench-core is the core component of NDBench, where one can further tune workload settings. 

![NDBench Architecture](https://cloud.githubusercontent.com/assets/4562887/20361729/8d194d9e-abed-11e6-92c4-8379bf8ed90d.png)

NDBench can be used from either the command line (using REST calls) or from a web-based user interface (UI).


