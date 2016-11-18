NDBench Plugins are implemented by leveraging [Guice BindingAnnotations](https://github.com/google/guice/wiki/BindingAnnotations) and [Guice Extensions](https://github.com/google/guice/wiki/Multibindings)

Plugins are registered in `NdBench-Core` at startup with the help of [Guice MapBinder](https://github.com/google/guice/wiki/Multibindings) implementation. 

All classes which are annotated with [@NdBenchClientPlugin](https://github.com/Netflix/ndbench/blob/master/ndbench-api/src/main/java/com/netflix/ndbench/api/plugin/annotations/NdBenchClientPlugin.java) are installed/ registered as plugins at startup time.

At runtime, one of the installed/ registered plugins are loaded based on the REST call (`/REST/ndbench/driver/init/<PluginName>`) for initialization.

As these plugins are loaded, [NdBenchDriver](https://github.com/Netflix/ndbench/blob/master/ndbench-core/src/main/java/com/netflix/ndbench/core/NdBenchDriver.java) uses [NdBenchClient](https://github.com/Netflix/ndbench/blob/master/ndbench-api/src/main/java/com/netflix/ndbench/api/plugin/NdBenchClient.java) interface to operate on underlying plugin implementation.