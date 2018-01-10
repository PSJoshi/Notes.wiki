General structure of elasticsearch API:
```
http://localhost:9200/index/type/document
```
An index is the parent structure and can be thought of as a database that houses many types. And index can represent any concept, but often will represent a whole system of components such as a shop or a bookstore. Types are contained in an index and are similar to database tables, with each type representing a collection of similar objects (like shirt or book). The document is a single instance or representation of an object of the parent type. Thus, for example, the book “My Experiments with Truth” may exist as a 'book' type in the index named 'bookstore'.

DELETE INDEX:
```
$ curl -XDELETE 'http://localhost:9200/bookstore'
```
DELETE TYPE:
```
$ curl -XDELETE 'http://localhost:9200/bookstore/book'
```
DELETE Single document:
```
$ curl -XDELETE 'http://localhost:9200/bookstore/book/1'
```
Get statistics of elastic database - say, threats_db
```
$ curl -XGET 'http://localhost:9200/threats_db/_stats?pretty'
```
Node stats
-----------
```
$ curl -XGET http://localhost:9200/_nodes/esnode0/stats?pretty
```
```
$ curl -XGET http://localhost:9200/_cat/nodes?v&h=n
```
Cluster health  
----------------
```
$ curl -XGET http://localhost:9200/_cluster/health?format=json
```
Indices health
---------------
```
$ curl -XGET http://localhost:9200/_cluster/health?level=indices&format=json
```
Shards health
-------------
```
$ curl -XGET http://localhost:9200/_cluster/health?level=shards&format=json
```
Disk allocation
----------------- 
```
$ curl -XGET http://localhost:9200/_cat/allocation?format=json
```
List all indices
------------------
```
$ curl -XGET "http://localhost:9200/_cat/indices?v"
```
Count the no of documents in index(vulnerabilities)
----------------------------------------------------
```
$ curl -XGET "http://localhost:9200/vulnerabilites/ssllabs/_count"
```
Get mapping
------------
```
$ curl -XGET http://localhost:9200/http-2017.12.31/_mapping
```
Create index using curl
------------------------
```
$ curl -H 'Content-Type: application/json' -XPUT "http://localhost:9200/vulnerabilites" -d \
'{
	"settings": {
		"index": {
			"refresh_interval": "15s",
			"number_of_shards": 2,
			"number_of_replicas": 1
		}
	}
}'
```
Pass json mappings to elastic index
------------------------------------
```
$ curl -H "Content-Type: application/json" -XPUT --data @elastic-mappings.json http://localhost:9200/vulnerabilities
```
Return all the records
-----------------------
```
$ curl -XGET http://localhost:9200/nodes_stats/_search?pretty=true&q={'matchAll':{''}}
```

* elastic cheatsheet - http://elasticsearch-cheatsheet.jolicode.com/
* Awesome elasticsearch - https://github.com/dzharii/awesome-elasticsearch

Elasticsearch monitoring
------------------------
* https://www.opsview.com/resources/elasticsearch/blog/elasticsearch-monitoring-tools
* https://medium.com/@dionnis/elasticsearch-monitoring-and-maintenance-tools-research-18c5fb45a747
* https://sematext.com/blog/x-pack-alternatives/
* https://stackify.com/monitoring-elasticsearch-getting-right/

* Extract elastic metrics and send it to grafana - https://github.com/trevorndodds/elasticsearch-metrics
* Openstack monitoring - https://logz.io/blog/openstack-monitoring/
* Monitor elasticsearch using graphite/grafana - https://logz.io/blog/monitor-elasticsearch-graphite-grafana/
* Send elastic statistics to graphite - https://github.com/mattweber/es2graphite
* Heartbeat monitoring using ELK - https://dzone.com/articles/monitor-service-uptime-with-heartbeat-and-the-elk


Elasticsearch tunning
----------------------
* Choosing a size for elastic nodes - https://qbox.io/support/article/choosing-a-size-for-nodes
* 10 elastic metrics to watch for - https://www.oreilly.com/ideas/10-elasticsearch-metrics-to-watch
* Configuring elastic for high performance - https://www.loggly.com/blog/nine-tips-configuring-elasticsearch-for-high-performance/
* Elasticsearch configuration and performance tunning - http://ozzimpact.github.io/development/elasticsearch-configuration-tuning
* Get most of elastic logs - https://logmatic.io/blog/get-the-most-of-your-elasticsearch-logs/
* Elasticsearch high performance tunning - https://www.loggly.com/blog/nine-tips-configuring-elasticsearch-for-high-performance/