TL;DR An example on how to create a plugin can be found in [ndbench-sample-plugin](https://github.com/Netflix/ndbench/tree/master/ndbench-sample-plugins)

## Package
The first step is to create a package with the corresponding name of the plugin suite. For example see [ndbench-sample-plugins](https://github.com/Netflix/ndbench/tree/master/ndbench-sample-plugins) for a test plugin suite, [ndbench-dyno-plugins](https://github.com/Netflix/ndbench/tree/master/ndbench-dyno-plugins) for Dynomite plugins and [ndbench-cass-plugins](https://github.com/Netflix/ndbench/tree/master/ndbench-cass-plugins) for Cassandra plugins and so forth.

## NdBenchBaseClient
Developing a plugin requires extending NdBenchBaseClient and adding the annotation on `NdBenchClientPlugin`. Hence the class declaration can be as follows

```
@Singleton
@NdBenchClientPlugin("<PluginName>")
public class <ClassName> extends NdBenchBaseClient {
...
}
```

`NdBenchBaseClient` implements `NdBenchClient`, hence the following commands can be used in the plugin

* Initialize: `void init(DataGenerator dataGenerator) throws Exception;`
* Shutdown: `void shutdown() throws Exception;`
* Perform a single read operation: `String readSingle(final String key) throws Exception;`
* Perform a single write operation: `String writeSingle(final String key) throws Exception;`
* Getting connection information: `String getConnectionInfo() throws Exception;`
* Run workflow for functional test: `String runWorkFlow() throws Exception;`

## Compile Plugins
Inside the package, a `build.gradle` is needed. An example on how to add one or more plugins is seen below


```
dependencies {
    compile project(':ndbench-api')

    // Add dependencies needed for plugin below
    
    //Datastax - Cassandra Java driver
    compile group: 'com.datastax.cassandra', name: 'cassandra-driver-core', version: '3.1.0'
}
```

The package finally needs to be added in [settings.gradle](https://github.com/Netflix/ndbench/blob/master/settings.gradle). Example of adding package to `settings.gradle`

```include 'ndbench-sample-plugins', 'ndbench-dyno-plugins'```
## Verifying Plugin

In order to verify if plugin has been loaded, check the output for logs for the following

`
INFO NdBenchGuiceModule:84 - Installing NdBenchClientPlugin: com.netflix.ndbench.plugin.sample.InMemoryTestPlugin with Annotation: InMemoryTest
`

# Dynamic Plugin

Dynamic Plugin in NDBench is supported for `Java`/ `Groovy script`. A user can write scripts in `Java`/`Groovy` to add new workloads without going through compile, build and deployment phases for any quick or short running workloads. Dynamic Plugin is just an implementation of the `NdBenchClient` plugin interface. 

Below is an example of one such Dynamic Plugin

```
package com.netflix.ndbench.plugin.sample;

    import com.google.common.collect.Maps;
    import com.netflix.ndbench.api.plugin.DataGenerator;
    import com.netflix.ndbench.api.plugin.NdBenchClient;
    import com.netflix.ndbench.api.plugin.annotations.NdBenchClientPlugin;
    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;

    import java.util.Map;

    @NdBenchClientPlugin("DynamicPlugin1")
    public class DynamicPlugin1 implements NdBenchClient{
        private static final Logger Logger = LoggerFactory.getLogger(DynamicPlugin1.class);

        private final Map<String, String> data = Maps.newConcurrentMap();

        private DataGenerator dataGenerator;
        private static final String ResultOK = "Ok";
        private static final String CacheMiss = null;



        /**
         * Initialize the client
         *
         * @throws Exception
         */
        @Override
        public void init(DataGenerator dataGenerator) throws Exception {
            this.dataGenerator = dataGenerator;
            Logger.info("Initialized DynamicPlugin1");
        }

        /**
         * Perform a single read operation
         *
         * @param key
         * @return
         * @throws Exception
         */
        @Override
        public String readSingle(String key) throws Exception {
            String res = data.get(key);
            if(res!=null)
            {
                if(res.isEmpty())
                {
                    throw new Exception("Data retrieved is not ok ");
                }
            }
            else
            {
                return CacheMiss;
            }

            return ResultOK;
        }

        /**
         * Perform a single write operation
         *
         * @param key
         * @return
         * @throws Exception
         */
        @Override
        public String writeSingle(String key) throws Exception {
            data.put(key, this.dataGenerator.getRandomValue());
            return ResultOK;
        }

        /**
         * shutdown the client
         */
        @Override
        public void shutdown() throws Exception {
            Logger.info("Shutting down InMemoryTestPlugin");

        }

        /**
         * Get connection info
         */
        @Override
        public String getConnectionInfo() throws Exception {
            return String.format("DynamicPlugin1 - ConnectionInfo :: Key Count: "+data.size());
        }

        /**
         * Run workflow for functional testing
         *
         * @throws Exception
         */
        @Override
        public String runWorkFlow() throws Exception {
            return null;
        }
    }
```
