The following diagram shows the architecture of NDBench. The framework consists of three components:
* **Core**: The workload generator
* **API**: Allowing multiple plugins to be developed against NDBench
* **Web**: The UI and the servlet context listener

We currently provide the following client plugins -- [Datastax Java Driver for C*](https://github.com/datastax/java-driver) (CQL), [Astyanax for C*](https://github.com/Netflix/astyanax) (Thrift), Elasticsearch API, and [Dyno](https://github.com/Netflix/dyno) (Jedis support). Additional plugins can be added, or a user can use dynamic scripts in Groovy to add new workloads. Each driver is just an implementation of the Driver plugin interface. 

NDBench-core is the core component of NDBench, where one can further tune workload settings. 

![NDBench Architecture](https://cloud.githubusercontent.com/assets/4562887/20361729/8d194d9e-abed-11e6-92c4-8379bf8ed90d.png)

NDBench can be used from either the command line (using REST calls) or from a web-based user interface (UI).

# NDBench UI
![ndbench-ui-2](https://cloud.githubusercontent.com/assets/4562887/20361757/adb69156-abed-11e6-80bf-f1069df32db4.jpg)

A screenshot of the NDBench Runner (Web UI) is shown above. Through this UI, a user can select a cluster, connect a driver, modify settings, set a load testing pattern (random or sliding window), and finally run the load tests. Selecting an instance while a load test is running also enables the user to view live-updating statistics, such as read/write latencies, requests per second, cache hits vs. misses, and more.


