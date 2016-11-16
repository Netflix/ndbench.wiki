NDBench leverages [Guice](https://github.com/google/guice) to reduce repetition and in favor of a more readable configuration. The registration of the listener takes place in the [web.xml](https://github.com/Netflix/ndbench/blob/master/ndbench-web/src/main/webapp/WEB-INF/web.xml). [InjectedWebListener](https://github.com/Netflix/ndbench/blob/master/ndbench-web/src/main/java/com/netflix/ndbench/defaultimpl/InjectedWebListener.java) is the logical place where the injectors are created and configured.


## Default Implementation

        bind(IConfiguration.class).to(NdBenchConfiguration.class);
        bind(NdBenchMonitor.class).to(FakeMonitor.class);
        bind(IClusterDiscovery.class).to(LocalClusterDiscovery.class);
        bind(DataGenerator.class).to(StringDataGenerator.class);

To use NDBench on AWS, you need to replace `LocalClusterDiscovery` with `AWSLocalClusterDiscovery`.

### How to Use Configuration source:

Properties inherently use [Archaius](https://github.com/Netflix/Archaius) configuration. Hence you can either configure the properties or pass them through local properties. (e.g. [laptop.properties](https://github.com/Netflix/ndbench/tree/master/ndbench-web/src/main/resources) or System properties)