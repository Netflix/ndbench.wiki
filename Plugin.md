# Creating a Plugin

TL;DR An example on how to create a plugin can be found in [ndbench-sample-plugin](https://github.com/Netflix/ndbench/tree/master/ndbench-sample-plugins)

## Package
The first step is to create a package with the corresponding name of the plugin suite. For example see [ndbench-sample-plugins](https://github.com/Netflix/ndbench/tree/master/ndbench-sample-plugins) for a test plugin suite, [ndbench-dyno-plugins](https://github.com/Netflix/ndbench/tree/master/ndbench-dyno-plugins) for Dynomite plugins and [ndbench-cass-plugins](https://github.com/Netflix/ndbench/tree/master/ndbench-cass-plugins) for Cassandra plugins and so forth.


## Compile Plugins
Inside the package, a `build.gradlew` is needed. An example on how to add one or more plugins is seen below


```
dependencies {
    compile project(':ndbench-api')
    //Datastax - Cassandra Java driver
    compile group: 'com.datastax.cassandra', name: 'cassandra-driver-core', version: '3.1.0'

    //Netflix - Cassandra Astyanax
    compile group: 'com.netflix.astyanax', name: 'astyanax-core', version: 'latest.release'
    compile group: 'com.netflix.astyanax', name: 'astyanax-thrift', version: 'latest.release'
    compile group: 'com.netflix.astyanax', name: 'astyanax-cassandra', version: 'latest.release'
}
```

## Plugin API


## Checking Plugin

In order to verify if plugin has been loaded, check the output for logs for the following

`
INFO NdBenchGuiceModule:84 - Installing NdBenchClientPlugin: com.netflix.ndbench.plugin.sample.InMemoryTestPlugin with Annotation: InMemoryTest
`
