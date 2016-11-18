NDBench leverages [Guice](https://github.com/google/guice) to reduce repetition and in favor of a more readable configuration. The registration of the listener takes place in the [web.xml](https://github.com/Netflix/ndbench/blob/master/ndbench-web/src/main/webapp/WEB-INF/web.xml). [InjectedWebListener](https://github.com/Netflix/ndbench/blob/master/ndbench-web/src/main/java/com/netflix/ndbench/defaultimpl/InjectedWebListener.java) is the logical place where the injectors are created and configured.


## Default Implementation

        bind(IConfiguration.class).to(NdBenchConfiguration.class);
        bind(NdBenchMonitor.class).to(FakeMonitor.class);
        bind(IClusterDiscovery.class).to(LocalClusterDiscovery.class);
        bind(DataGenerator.class).to(StringDataGenerator.class);

To use NDBench on AWS, you need to replace `LocalClusterDiscovery` with `AWSLocalClusterDiscovery`.

## How to Use Configuration Properties:

[Configuration Package](https://github.com/Netflix/ndbench/tree/master/ndbench-core/src/main/java/com/netflix/ndbench/core/config) provides a variety of properties which can be used to configure NDBench

[PropertiesConfigSource](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/java/com/netflix/ndbench/core/config/PropertiesConfigSource.java)  class reads properties from "NdBench.properties" and reads all the properties provided in configuration.

[System Properties](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/java/com/netflix/ndbench/core/config/SystemPropertiesConfigSource.java) class reads properties from "System.getProperties()" and reads all the properties provided.

[Properties Interface](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/java/com/netflix/ndbench/core/config/IConfiguration.java) This interface is a placeholder for all the methods related to configuration.

[Properties Implementor](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/java/com/netflix/ndbench/core/config/NdBenchConfiguration.java) This class implements above interface and also provides default properties to use.

### How to Use Properties:

Properties inherently use [Archaius](https://github.com/Netflix/Archaius) configuration.

But you can use any of the above methods to supply properties whichever way you would like. (eg. [NdBench.properties](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/resources/NdBench.properties) or System properties)

_**Another way**_ to provide your properties is by  implementing IConfiguration interface.









