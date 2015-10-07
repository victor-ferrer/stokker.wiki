Note: This is a draft

## How to run the Stokker and PortfolioManager services

Both services are Spring-Boot-based, so you can easily run them by executing either of these command sets from the project root directory:

`mvn spring-boot:run `

`java -jar /target/*.jar`

In either case, the application will launch a local elasticsearch node where data will be indexed.

## Elastic Search Profiles
There are two profiles (in case of the Stokker service) in which you can run:
* **default** (set by default): The elastic search node is embedded in the Stokker Java VM
* **remote-es-node**: The elastic search node is an external one running in an IP:PORT to be established by using the property `spring.data.elasticsearch.cluster-nodes: [IP]:[PORT]`

These profiles can be activated by using the property `spring.profiles.active`

## Running Elastic Search in a Docker container
(These instructions assume that you have Docker already installed)

* Get the Docker image for ElasticSearch 1.7:

$ docker pull elasticsearch:1.7
* Run it

`$ docker run -p 9200:9200 -p 9300:9300  -d elasticsearch:1.7 --cluster.name=stokker`

## Running Kibana in a Docker container
(These instructions assume that you have Docker already installed)
* Once you have the ElasticSearch node running, check the container name given to it:

`$ docker ps`

* Run Kibana and link with ES

`$ docker run -P --link [name_of _the_ES_node][:elasticsearch -d kibana:4.1.1`