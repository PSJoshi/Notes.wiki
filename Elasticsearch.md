General structure of elasticsearch API:

localhost:9200/index/type/document

An index is the parent structure and can be thought of as a database that houses many types. And index can represent any concept, but often will represent a whole system of components such as a shop or a bookstore. Types are contained in an index and are similar to database tables, with each type representing a collection of similar objects (like shirt or book). The document is a single instance or representation of an object of the parent type. Thus, for example, the book “My Experiments with Truth” may exist as a 'book' type in the index named 'bookstore'.

DELETE INDEX:
$ curl -XDELETE 'http://localhost:9200/bookstore'

DELETE TYPE:
$ curl -XDELETE 'http://localhost:9200/bookstore/book'

DELETE Single document:
$ curl -XDELETE 'http://localhost:9200/bookstore/book/1'

Get statistics of elastic database - say, threats_db
$ curl -XGET 'http://localhost:9200/threats_db/_stats?pretty'

Node stats
-----------
$ curl -XGET http://localhost:9200/_nodes/esnode0/stats?pretty

curl -XGET http://localhost:9200/_cat/nodes?v&h=n

Cluster health  
----------------
$ curl -XGET http://localhost:9200/_cluster/health?format=json

Indices health
---------------
$ curl -XGET http://localhost:9200/_cluster/health?level=indices&format=json

Shards health
-------------
$ curl -XGET http://localhost:9200/_cluster/health?level=shards&format=json

Disk allocation
----------------- 
$ curl -XGET http://localhost:9200/_cat/allocation?format=json

