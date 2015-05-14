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

- [try online](http://console.neo4j.org/)
