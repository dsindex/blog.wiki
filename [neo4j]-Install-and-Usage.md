- [overview](http://devopser.me/neo4j-graph-database/)
- how to install [neo4j](https://github.com/neo4j/neo4j)
  - download [released version](http://neo4j.com/download/)
  - install maven for source building
  - install java7, graphviz, nodejs, npm 
    : [how to install nodejs, npm](https://gist.github.com/isaacs/579814)
- run
```
cd neo4j-community-2.2.1
cd conf
vi neo4j-server.properties
   org.neo4j.server.webserver.address=your_address
vi neo4j.properties
   node_auto_indexing=true
   node_keys_indexable=name,synonyms
   relationship_auto_indexing=true
   relationship_keys_indexable=name
cd ../bin
./neo4j start 
or
./neo4j console
visit http://your_address:7474/
```  
- [try online](http://console.neo4j.org/)
- fulltext indexing
  - [manual](http://neo4j.com/docs/snapshot/rest-api-configurable-auto-indexes.html)
  - [example](http://jexp.de/blog/2014/03/full-text-indexing-fts-in-neo4j-2-0/)
- bulk insert
  - [create nodes bulk upload with csv](http://neo4j.com/docs/stable/query-load-csv.html#load-csv-import-data-from-a-csv-file)
  - create relationships
    - [cyper query](http://neo4j.com/docs/stable/query-create.html) 
    - [rest api](http://neo4j.com/docs/stable/rest-api-relationships.html#rest-api-create-relationship)
- bulk insert using 'neo4j-import'
  - command
  ```
  ./bin/neo4j-import --into ./data/person.db --nodes person.csv --relationships:HAS_PARENT parent_rel.csv --skip-bad-relationships true --stacktrace true 
  ```
  - nodes
  ```
  id:id(Person),name,synonyms,job,age:int,....,homepage,:LABEL
  1,홍길동,동해번쩍,괴도,25,....,http://....,Person
  ....
  ```
  - relationships
  ```
  :START_ID(Person),relname,:END_ID(Person)
  1,"parent",0
  10,"parent",0
  100,"parent",2
  ....
  => START_ID,END_ID 사이 필드는 relationship의 properties, 생략가능하다.
  ```