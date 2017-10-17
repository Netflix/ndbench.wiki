
0. Start Elasticsearch in Docker (this might take a couple of minutes to download if you haven't set it up yet.)
```
docker run  -e xpack.security.enabled=false --name=elastic -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:5.6.3
```
1. Setup datastore specific environment variables for Elasticsearch:  
```
export CONTAINER_SPECIFIC_SETTINGS="-Dndbench.config.es.hostName=datastore"
```

