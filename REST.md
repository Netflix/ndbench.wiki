NdBench REST API
===================

Common prefix
--------------

It will depend on how you deploy your application.

The default prefix used in NDBench is as follows 

> http://`<HostName>`:`<ContainerPort>`/REST/ndbench/`<Module>`/`<API>`

In our case, we use it with following prefix: "http://127.0.0.1:7001/REST/ndbench"

E.g. to invoke getdrivers, which is under "/driver" module, the REST call would be "http://127.0.0.1:7001/REST/ndbench/driver/getdrivers"

#### NdBench Driver Resource REST API

| Module | API |Description| Query params|
| :------- | :------- | :---- | :--- |
|/driver|/initfromscript| Initializes dynamic plugin from script ||
|/driver|/startDataFill|Start the data fill process||
|/driver|/startDataFillAsync|Start the data fill process asynchronously.||
|/driver|/startConditionalDataFill|Starts the conditional data fill process.||
|/driver|/startVerifyDataFill| Starts the verification for data fill process||
|/driver|/stopDataFill| Stops data fill process||
|/driver|/shutdownDataFill| stops data fill process||
|/driver|/init/{client}|Initializing the client defined in {client}| client name|
|/driver|/start|Starts the NDBench test both read and write||
|/driver|/startReads|Starts the NDBench read tests||
|/driver|/stopReads|Stops the NDBench read tests||
|/driver|/startWrites|Starts the NDBench write tests||
|/driver|/stopWrites|Stops the NDBench read tests||
|/driver|/stop|Stops the NDBench test both read and write||
|/driver|/readSingle/{key}| Reads single key from initialized driver| key|
|/driver|/writeSingle/{key}|Writes single key to initizlied driver|key|
|/driver|/stats|Gets NDBench stats||
|/driver|/getReadStatus| Gets NDBench read status ||
|/driver|/getWriteStatus|Gets NDBench write status||
|/driver|/shutdownclient| disconnets and calls shudown process/ method on plugins. It also stop running reads and writes||
|/driver|/getdrivers|Gets the list of drivers||
|/driver|/getserverstatus|Returns a JSON for the status of the server||
|/driver|/runworkflow|Runs NDBench workflow process ||


#### NdBench Cluster Resource REST API

| Module | API |Description| Query params|
| :------- | :------- | :---- | :--- |
|/cluster|/list| To get list of NdBench cluster available in the environment/ datacenter/ AWS region  ||
|/cluster|/{clusterNane}/list| To get the list of instances available for a given NdBench cluster||


#### NdBench Config Resource REST API

| Module | API |Description| Query params|
| :------- | :------- | :---- | :--- |
|/config|/list| To get list of NdBench configurations available for NdBench core module  ||
|/config|/set| **POST** request with `JSON` map of <key, value> pairs of configurations to set| Input JSON body would be serialized to `Map<String,String>`|
|/config|/tunable/list| To get list of NdBench *Tunable* / Runtime change-able configurations available for NdBench core module  ||
|/config|/set| **POST** request with `JSON` map of <key, value> pairs of *Tunable* / Runtime change-able configurations to set| Input JSON body would be serialized to `Map<String,String>`|






