- how to install [neo4j](https://github.com/neo4j/neo4j)
  - download [released version](http://neo4j.com/download/)
  - install java7, maven, graphviz
  - install nodejs, npm 
    : [how to install nodejs, npm](https://gist.github.com/isaacs/579814)
  - if fail on 'build browser'
  ```
  Failed to execute goal org.apache.maven.plugins:maven-antrun-plugin:1.6:run (default) on project neo4j-browser: An Ant BuildException has occured: unless=cmdsuccess
  ....
  mvn install -DskipBrowser
  or just
  mvn clean install -DminimalBuild -DskipBrowser
  ```
  - again if fail
  ```
  Failed to execute goal on project neo4j-server: Could not resolve dependencies for project org.neo4j.app:neo4j-server:jar:2.3-SNAPSHOT: Failed to collect dependencies at org.neo4j.app:neo4j-browser:jar:2.3-SNAPSHOT: Failed to read artifact descriptor for org.neo4j.app:neo4j-browser:jar:2.3-SNAPSHOT: Could not transfer artifact org.neo4j.app:neo4j-browser:pom:2.3-SNAPSHOT from/to java.net (http://download.java.net/maven/2/): Access denied to: http://download.java.net/maven/2/org/neo4j/app/neo4j-browser/2.3-SNAPSHOT/neo4j-browser-2.3-SNAPSHOT.pom , ReasonPhrase:Forbidden. -> [Help 1]
  
  ```

- [try online](http://console.neo4j.org/)
