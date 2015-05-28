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
cd ../bin
./neo4j start 
or
./neo4j console
visit http://your_address:7474/
```  
- [try online](http://console.neo4j.org/)
