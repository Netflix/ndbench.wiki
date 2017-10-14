NdBench Elasticsearch Plugin Configuration
===================

NdBench configuration is backed by **Netflix OSS Archaius2** implementation

----------

Default configuration prefix - `ndbench.config.`

> **Note:**
Every configuration property has to be prefixed with the configuration prefix mentioned above

#### Elasticsearch Plugin common configurations

| Config Name     | Default value | Description   |
| :------- | :---- | :--- |
|es.cluster|es_ndbench_test|  Elasticsearch cluster to which requests will be issued, as returned by the getEndpoints() method of any IClusterDiscovery implementation you bind in via Guice. As an alternative you may simply use the hostName property (which will override any setting you define for this property.)|
|es.hostname|localhost| Force  a particular host to be used when connecting to Elasticsearch (bypassing use of Eureka discovery)|
|es.restClientPort|9200| Force a particular port to be used when connecting to Elasticsearch (bypassing   any IClusterDiscovery implementation you may have wired in via Guice)|
|es.isSequentialWriteEnabled|true| Indicates whether sequential writes are enabled |
|es.getMaxSequentialRowCount|50L|used only by native transport plugin to determine how many reads or writes to perform during workflow   |
|es.indexName|ndbench_index| Index name to be used for reading and writing from Elasticsearch|
|es.bulkWriteBatchSize|1000|If 0 then the BULK API will not be used, else if < 0 an error is raised, otherwise this setting determines how many documents to write in a given batch.  |

