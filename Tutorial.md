This section provides tutorial guides to benchmarking data store performance with NDBench. 

Please note that this is a work-in-progress, and also it describes components that are yet to be open sourced.

First we describe the generic set-up steps that need to be done for every data store. Separate sections then describe steps that are data store-specific. Each tutorial assumes you are using Linux and have curl, Gradle (4.1+), and Docker(1.12.6+) installed (steps for Mac development environments will be similar, but probably not identical -- please feel free to add additional documentation for other environments!)


## Generic (Data Store Independent) Set-up Steps ##

The diagram below illustrates how you would setup up Ndbench to run within a Docker container targeting read-write operations at one of the supported data stores, also running within Docker.  Of course it is unlikely you would want  to deploy mission critical services to Docker containers running on a random laptop. This tutorial is only intended to get you up and running in the simplest, most generic environment so that you can then move on to trying things out in a more realistic setting.

![tutorial overview diagram](https://github.com/Netflix/ndbench/blob/master/img/tutorial.final.png)

We first provide a high level overview of the steps, and then list the specific commands you need to run.



## Generic  Set-up Steps Overview ##

1. Download source code from github

2. Issue gradle commands to build the Ndbench .war archive from source

3. Download Docker container images from the central public Docker registry.

4. Launch the Docker images you downloaded  (actually this step and the previous one are performed using one command.) Note that 
   in this step you run whatever data store you are launching in a *named* Docker container. Then when you launch Tomcat in Docker you 
   link the Tomcat container to the named container (using whatever name you decided on) so that Tomcat can reach the exposed port
   in the Docker container running your data store.  

   Note that when you launch Tomcat in Docker you will mount a host side directory and map that to a path in the container 
   such that on the host side you can copy files and they will then be visible in the container.

5. Deploy the ndbench .war to the directory on the host that is mounted to be visible in the container.

6. Issue REST commands to initialize the driver for the data source you are benchmarking, then start reads or writes, or both. 

 



***

Feel free to contribute more tutorials !
