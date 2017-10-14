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
|es.Cluster|es_testing241| Default Elasticsearch cluster to be used|
|es.nodesRefreshPeriodSeconds|60L| Time interval in seconds used to query Discovery service for the list of cluster nodes|
|es.totalRows|10000000L| Total number of rows to used while generating load|
|es.isDebugEnabled|false| Indicates whether debug logs are enabled or not|
|es.isReadAndSearchEnabled|false| Indicates whether both read (get) by document ID and get via search are enabled when doing reads (e.g., via /readSingle, etc.)|
|es.hostname|""| Force  a particular host to be used when connecting to Elasticsearch (bypassing use of Eureka discovery)|
|es.port|""| Force a particular port to be used when connecting to Elasticsearch (bypassing use of Eureka discovery)|
|es.isSequentialWriteEnabled|true| Indicates whether sequential writes are enabled |
|es.getMaxSequentialRowCount|50L|used only by native transport plugin to determine how many reads or writes to perform during workflow   |
|es.indexName|ndbench_index| Index name to be used for reading and writing from Elasticsearch|
|es.bulkWriteBatchSize|1000|If isBulkWrite is true, determines how many documents to write in a given batch. Note size of a bulk write batch -- should  be < totalRows, otherwise no writes will be performed |



#### Caveats
Bulk write configuration is only respected by the REST-based driver for Elasticsearch, it is currently ignored by the native transport driver.


