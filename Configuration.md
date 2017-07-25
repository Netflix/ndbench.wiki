NDBench leverages [Guice](https://github.com/google/guice) to reduce repetition and in favor of a more readable configuration. The registration of the listener takes place in the [web.xml](https://github.com/Netflix/ndbench/blob/master/ndbench-web/src/main/webapp/WEB-INF/web.xml). [InjectedWebListener](https://github.com/Netflix/ndbench/blob/master/ndbench-web/src/main/java/com/netflix/ndbench/defaultimpl/InjectedWebListener.java) is the logical place where the injectors are created and configured.


## Default Implementation
```python
bind(NdBenchMonitor.class).to(FakeMonitor.class);
bind(IClusterDiscovery.class).to(LocalClusterDiscovery.class);
bind(DataGenerator.class).to(StringDataGenerator.class);
```

To use NDBench on AWS, you need to replace `LocalClusterDiscovery` with `AWSLocalClusterDiscovery`.

NdBench Configuration
===================

## How to Use Configuration and Properties.

NdBench configuration is backed by **Netflix OSS** - **[Archaius2](https://github.com/Netflix/archaius/tree/2.x)** implementation.

----------


Default Configuration prefix - `ndbench.config.`. For example `ndbench.config.numKeys`.


Configurations at component level 
-------------


> **Note:**
Every config has to be prefixed with configuration prefix mentioned above


[Archaius2](https://github.com/Netflix/archaius/tree/2.x) provides a variety of property sources which can be used to configure NDBench


#### Data generator configurations

| Config Name     | Default value | Description   |
| :------- | :---- | :--- |
| numKeys | 1000 |  Number of Keys to be generated and stored in memory of NdBench instance.. The number of keys you allocate may impact how your benchmark runs for plug-in clients that perform UPSERT style writes (that is: writes which create an object if the corresponding key is not present, and which update the object it if its key exists). This occurs with the Elasticsearch REST client, for example: if the number of writes you perform starts to exceed the number of keys alloted then you will see the document count in your test index cease to increase.)    |
| numValues    | 200   |  Number of values to be generated and stored in memory of NdBench instance   |
| dataSize     | 128    |  Data Size of each column/ item  |
| backfillStartKey | 1 | StartKey for the backfill to be started from |
| useVariableDataSize	| false | Indicates whether to use variable data size/ payload for generating the `Values`|
|dataSizeLowerBound	| 1000 | Lower bound of data size in bytes in case of variable data size is generated|
|dataSizeUpperBound	| 5000 | Upper bound of data size in bytes in case of variable data size is generated|
|useStaticData	| false | Indicates whether to use static data/payload for generating the `Values`|
| preLoadKeys | false | Indicates whether keys to be generated and stored in it's in-memory(JVM) for the duration NdBench's runtime life cycle|


#### Threads/ Workers configurations

| Config Name     | Default value | Description   |
| :------- | :---- | :--- |
| numWriters | 1 |  Number of writer threads to used |
| numReaders    | 1   |  Number of reader threads to be used|
| numBackfill     | 1    |  Number of backfill threads to be used  |
| writeRateLimit     | 100    |  Number of writes per sec per NdBench instance |
| readRateLimit     | 100    |   Number of reads per sec per NdBench instance  |



#### Tasks(Write/Read) configurations

| Config Name     | Default value | Description   |
| :------- | :---- | :--- |
| writeEnabled | 1 |  Number of writer threads to used |
| readEnabled | 1   |  Number of reader threads to be used|
| backfillStartKey     | 1    |  Number of backfill threads to be used  |


#### Debug configurations
| Config Name     | Default value | Description   |
| :------- | :---- | :--- |
| statsUpdateFreqSeconds | 5 | Debug log stats update frequency in seconds |
| statsResetFreqSeconds | 200 | Debug log stats reset frequency in seconds |


#### Auto-tune related configurations
| Config Name     | Default value | Description   |
| :------- | :---- | :--- |
| autoTuneEnabled | false | whether or not the benchmark driver will attempt to use auto-tuning to find optimal read and write rate limits |
| autoTuneRampPeriodMillisecs | 60 | the period within which the driver will attempt to raise  a rate limit from its initial to its final value -- must be an integral multiple of _autoTuneIncrementIntervalMillisecs_.|
| autoTuneIncrementIntervalMillisecs | 1 | the number of steps within which the driver will attempt to adjust a rate limit from its initial to its final value, as given by the formula: _autoTuneRampPeriodMillisecs / autoTuneIncrementIntervalMillisecs_ |
| autoTuneFinalWriteRate | 1000 | the upper bound on the write rate limit that the driver will attempt to adjust to if _autoTuneEnabled_ is set to true |



### How to Use Properties:

Properties inherently use [Archaius](https://github.com/Netflix/Archaius) configuration.

But you can use any of the [Archaius2](https://github.com/Netflix/archaius/tree/2.x) property source methods to supply properties whichever way you would like. (eg. [application.properties](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/resources/application.properties) or System properties)

_**Another way**_ to provide your properties is by implementing IConfiguration interface.


### Auto-tuning

Some plugin-implementations may elect to support _auto-tuning_ to minimize the manual overhead of figuring out 
the read or write rate limit at which performance starts to fall below some configurable threshold.  

In a nutshell, this technique involves (i) setting the 
initial read/write limit for your benchmark run to a low enough level that is guaranteed
not to overload the data store  you are benchmarking,  and then (ii) using a benchmark driver plug-in that provides an  implementation for  the
autoTune[Write/Read]RateLimit methods. These methods will first examine  three things: (1) events which encode the results of
read/write operations, (2) run time statistics, and (3) the currentRateLimit. After interpretting  these
three pieces of information these methods  will return a new recommended rate limit (which may be higher or
lower than currentRateLimit.)   (As a user you don't have to write these methods, but you can only take advantage of auto-tuning if you use a plug-in that has these methods implemented.)


The benchmark driver will attempt to raise  a rate limit from its initial to its final value in a fixed number of 
 steps, given by the formula: _autoTuneRampPeriodMillisecs / autoTuneIncrementIntervalMillisecs_.  At each step the 
 new candidate limit should be determined by the previous value for the rate PLUS _(final rate - initial rate) / number-of-steps_,
 rounded down to the nearest integer.
 

This feature is experimental. The first plug-in which implements it (Elastic search REST client plug-in) only 
implements auto-tuning for write operations, and this plug-in is yet to be open-sourced.


Plug-in authors wishing to support this extension should provide an implementation for the 
autoTuneReadRateLimit of 
[@NdBenchAbstractClient](https://github.com/Netflix/ndbench/blob/master/ndbench-api/src/main/java/com/netflix/ndbench/api/plugin/NdBenchAbstractClient.java) 






