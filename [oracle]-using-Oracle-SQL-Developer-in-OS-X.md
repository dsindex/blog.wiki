[download](http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html?ssSourceSiteId=ocompl)  

* upgrade JDK(1.7.0_51 <= ver < 1.8)
* edit ~/.profile

```bash
export JAVA_HOME=`/usr/libexec/java_home -v 1.7`
```

* ssh tunnel
  - 로컬에서 DB 서버로 직접 연결이 안될 경우 ssh tunnel을 사용해서 접근
  - 우선 어떤 서버에서 DB 서버로 연결은 가능해야한다. 

```bash
> ssh -L localport:db_ip:db_port  remote_server_id@remove_server
```

  - 이제 Oracle SQL Developer client에서 '127.0.0.1', 'localport'로 해당 DB 접속