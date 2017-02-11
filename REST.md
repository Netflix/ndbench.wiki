# REST interface

The default prefix used in NDBench is as follows 

`http://localhost:8080/ndbench/driver`

The following operations are available

* `/initfromscript `: Initializing dynamic plugin from script
* `/startDataFill `: Start the data fill process
* `/startDataFillAsync `: Start the data fill process asynchronously.
* `/startConditionalDataFill `:
* `/startVerifyDataFill `: 
* `/stopDataFill `: 
* `/shutdownDataFill `: 
* `/init/{client}`:  Initializing the client defined in `{client}`
* `/start`: Starts the NDBench test
* `/stop`: Stops the NDBench test
* `/startReads`:  Starts the NDBench read tests
* `/stopReads`:  Stops the NDBench read tests
* `/startWrites`:  Starts the NDBench read tests
* `/stopWrites`:  Stops the NDBench read tests
* `/readSingle/{key}`:
* `/writeSingle/{key}`:
* `/stats`: NDBench stats
* `/getReadStatus`: 
* `/getWriteStatus`: 
* `/shutdownclient`:
* `/getdrivers`: Getting the list of drivers
* `/getserverstatus`: Returns a JSON for the status of the server
* `/runworkflow`:

