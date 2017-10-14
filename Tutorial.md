
###  Benchmarking Elasticsearch using a Built-from-source Ndbench .war, Deployed to Tomcat 

This tutorial assumes you are running Linux and have curl,  Gradle (4.1+), and Docker(1.12.6+) installed (steps for Mac development environments will be similar, but probably not identical.)

Important Note: This tutorial illustrates the use of ndbench via a client plugin that is not yet open sourced, but soon will be.

0. Start Elasticsearch in Docker -- might take a couple of minutes to download if you haven't set it up yet.
```
docker run  -e xpack.security.enabled=false --name=elastic -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:5.6.3
```


1. Clone the repository and build the .war file as follows: 
```
 clone git@github.com:Netflix/ndbench.git
 cd ndbench
 ./gradlew   clean build    # this will build the .war
 cp ./ndbench-web/build/libs/*.war /tmp/ndbench.war    #  copy .war to easy to remember spot

```

2. Start tomcat in Docker (with a host-resident directory mounted, to ease copying of the .war)
* You will link to the elastic search Docker instance via the hostname 'elastic', which Docker will kindly set up for you.
```
mkdir /tmp/deploy_dir
docker run -d -p 8080:8080  --link elastic -e CATALINA_OPTS="-Dndbench.config.es.hostName=elastic" -v /tmp/deploy_dir:/usr/local/tomcat/webapps/ tomcat:latest
tomcatContainerId=`docker ps -a | grep tomcat | sed -e's/tomcat.*//'`     
docker logs -f $tomcatContainerId      # tail the logs so you can see the progress of deployment
```

3. In another terminal from where you are tailing the tomcat logs, do the following
```
cp /tmp/ndbench.war /tmp/deploy_dir
```

4. The output of the tailed tomcat logs should contain some lines like this:

```
    Deploying web application archive [/usr/local/tomcat/webapps/ROOT.war]
       ...<more lines>...
    Installing NdBenchClientPlugin: com.netflix.ndbench.plugin.es.EsRestPlugin with Annotation: ES_REST
       ...<more lines>...
    Deployment of web application archive [/usr/local/tomcat/webapps/ROOT.war] has finished...
```

5. Verify the .war deployed successfully 
```
 curl localhost:8080/REST/ndbench/driver/getserverstatus
```
* You should see output like this:
  
```
{"ClientDrivers":["CassJavaDriverPlugin","DynoExtFunc","DynoGetSetPipeline",
   "DynoJedis","GeodeCloudPlugin","ES_REST","LocalDynomiteProxyPlugin","InMemoryTest".... more ...
```



6.  Initialize client and start writing
* Run the following command:
```
curl http://localhost:8080/REST/ndbench/driver/init/ES_REST
```
* You should see this output in the terminal window where you ran curl:
```
{"isSuccess":true,"message":"NdBench client initiated!"}
```
* And in the tailed log output of tomcat you should see lines like this: 
```
07:13:05,533  INFO NdBenchDriver:495 - Read RPS: 0, Write RPS: 0, total RPS: 0, Success Ratio: 0%
```
* Run the following command:
```
curl http://localhost:8080/REST/ndbench/driver/startWrites
```
* You should see this output in the terminal window where you ran curl:
```
 java.util.concurrent.TimeoutException  (a couple of these will appear initially, this is a known bug which will cause your initial success ratio to be slightly less than 100%)
08:56:40,417  INFO NdBenchDriver:495 - Read RPS: 0, Write RPS: 35, total RPS: 35, Success Ratio: 98%
08:56:45,417  INFO NdBenchDriver:495 - Read RPS: 0, Write RPS: 35, total RPS: 35, Success Ratio: 98%
 
```
7.  Verify that documents are being indexed into your Elasticsearch instance.
* Run the command  curl localhost:9200/_cat/indices?v a few times and notice how the documents are continually added into the default index (ndbench_index).

8.   < TO BE WRITTEN - show how ndbench statistics for total written match up with elastic search's count >

