

NdBench Plugins
===================
### Cassandra plugins

| PluginName |Domain| Description|
| :------- | :---- | :--- |
| CassJavaDriverGeneric | cass | Datastax Java driver plugin for read and write operations on tables - For details on the data model, refer this link - [datamodel](https://github.com/Netflix/ndbench/blob/master/ndbench-cass-plugins/src/main/java/com/netflix/ndbench/plugin/cass/CassJavaDriverGeneric.java#L120-L124)|
| CassJavaDriverBatch | cass | Cassandra plugin to test Batches - For details on the data model, refer this link - [datamodel](https://github.com/Netflix/ndbench/blob/master/ndbench-cass-plugins/src/main/java/com/netflix/ndbench/plugin/cass/CassJavaDriverBatch.java#L49-L52)|
|CassAstyanaxPlugin| cass | Astyanax Generic plugin - For details on the data model, refer this link - [datamodel](https://github.com/Netflix/ndbench/blob/master/ndbench-cass-plugins/src/main/java/com/netflix/ndbench/plugin/cass/CassAstyanaxPlugin.java)|
|ElassandraCassJavaDriverPlugin|cass|Elassandra (Elasticsearch + Cassandra) Plugin Generic - For more details, refer this link - [dataModel](https://github.com/Netflix/ndbench/blob/master/ndbench-cass-plugins/src/main/java/com/netflix/ndbench/plugin/elassandra/ElassandraCassJavaDriverPlugin.java)|

### Dynamodb plugins

| PluginName |Domain| Description|
| :------- | :---- | :--- |
|DynamoDB|DDB|DynamoDB Plugin Generic - For more details, refer this link - [IndexDetails](https://github.com/Netflix/ndbench/tree/master/ndbench-dynamodb-plugins)|

### Other plugins

| PluginName |Domain| Description|
| :------- | :---- | :--- |
|ElasticSearchPlugin|ES|ElasticSearch Plugin Generic - For more details, refer this link - [IndexDetails](https://github.com/Netflix/ndbench/blob/master/ndbench-es-plugins/src/main/java/com/netflix/ndbench/plugin/es/EsPlugin.java)|
|JanusGraph|JG|JanusGraph Plugin Generic - For more details, refer this link - [IndexDetails](https://github.com/Netflix/ndbench/tree/master/ndbench-janusgraph-plugins)|
|InMemoryPlugin|Test|InMemory Plugin - Sample in memory Hashmap PUT and GET test for Getting Started|
