NdBench REST API
===================

Common prefix
--------------

It will depend on how you deploy your application.

The default prefix used in NDBench is as follows 


In our case, we use it with following prefix: "http://127.0.0.1:7001/REST/ndbench/"

E.g. to invoke getdrivers, which is under "/driver", the call is "http://127.0.0.1:7001/REST/ndbench/driver/getdrivers"

#### NdBench Driver related REST API

| API |Description| Query params|
| :------- | :---- | :--- |
|/initfromscript| Initializes dynamic plugin from script ||
|/startDataFill|Start the data fill process||
|/startDataFillAsync|Start the data fill process asynchronously.||
|/startConditionalDataFill|Starts the conditional data fill process.||
|/startVerifyDataFill| Starts the verification for data fill process||
|/stopDataFill| Stops data fill process||
|/shutdownDataFill| stops data fill process||
|/init/{client}|Initializing the client defined in {client}| client name|
|/start|Starts the NDBench test both read and write||
|/startReads|Starts the NDBench read tests||
|/stopReads|Stops the NDBench read tests||
|/startWrites|Starts the NDBench write tests||
|/stopWrites|Stops the NDBench read tests||
|/stop|Stops the NDBench test both read and write||
|/readSingle/{key}| Reads single key from initialized driver| key|
|/writeSingle/{key}|Writes single key to initizlied driver|key|
|/stats|Gets NDBench stats||
|/getReadStatus| Gets NDBench read status ||
|/getWriteStatus|Gets NDBench write status||
|/shutdownclient| disconnets and calls shudown process/ method on plugins. It also stop running reads and writes||
|/getdrivers|Gets the list of drivers||
|/getserverstatus|Returns a JSON for the status of the server||
|/runworkflow|Runs NDBench workflow process ||


