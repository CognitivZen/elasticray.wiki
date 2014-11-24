![Elasticray](https://github.com/R-Knowsys/elasticray/blob/master/elasticray-logo.png)
### This app provides integration with Elasticsearch, the popular open source search server based on Apache Lucene

* [How To](https://github.com/R-Knowsys/elasticray/wiki/Quick-Install)
* [FAQ](https://github.com/R-Knowsys/elasticray/wiki/FAQ)
* [Latest Release](https://github.com/R-Knowsys/elasticray/releases/download/v1.0/elasticsearch-web-1.0.0.0.war)
* [More Documentation](https://github.com/R-Knowsys/elasticray/wiki/Elasticray-v1.0)
* [About us](http://www.rknowsys.com)


## How do I get started?
1. Ensure Liferay 6.2 running on Java 1.7 (Should work for Liferay 6.1 as long as Java version is 1.7).
1. Install elasticsearch.
1. Download Elasticsearch 1.4.0 at http://www.elasticsearch.org/download/
1. Start the elasticsearch server. (Go to elasticsearch-1.4.0 bin directory and double click on elasticsearch.bat windows batch file). 
1. Configure elasticsearch for Liferay
1. Add the following lines to the portal-ext.properties file which point to the correct ip address and port of elasticsearch server.
 `elasticsearch.serverIP=127.0.0.1`
 `elasticsearch.portNumber=9300`
 `elasticsearch.cluster.name=elasticsearch`
1. Restart liferay
1. Deploy elasticray (download from here) in your Liferay installation. 
1. Do a "Reindex all search indexes" on from control panel -> Server Administration

## What are Elasticray’s prerequisites?
1. Mandatory: Java 1.7
1. Elasticsearch: 1.4.0 
1. Liferay 6.2 CE GA2 (Java 1.7)

## What Liferay versions can I use with Elasticray?
Liferay 6.1 and Liferay 6.2 but mandatory Java 1.7 is required

## What DB engines can I use with elasticray ?
elasticray has been tested for Liferay + Elasticsearch + Mysql
It should work with any DB supported by Liferay - Oracle, Postgres. We have not tested with these DBs

## What Elasticsearch versions should I use with Elastciray?
Elasticsearch 1.4.0,
(Also tested with elasticsearch 1.3.2)

## Should I use the release version or download code from github?
Please use releases for production. [Elasticray v1.0](https://github.com/R-Knowsys/elasticray/releases/download/v1.0/elasticsearch-web-1.0.0.0.war)
Code is for development purposes only. Download code if you want to read it and/or contribute. Code is not be used for production.

## What is the use of Elasticray?
Its the simplest way to replace SOLR/lucene with elasticsearch in a Liferay deployment.
You get all features of SOLR with additional ease of elasticsearch clustering. While SOLR is a great tool, clustering SOLR is a tedious process requiring additional software like zookeper. (link please)
Elasticsearch has substantial performance improvements over SOLR. (links from net)

## What does “Elasticray” mean?
Elasticray is a combination of `Elastic`search and Life`ray`

## Is Elasticray stable?
Elasticray 1.0 is completely stable.

## Who’s behind Elasticray?
[R-Knowsys Technologies](www.rknowsys.com) - A boutique enterprise open source consulting company. www.rknowsys.com
