- [orientdb](http://orientdb.com/download/)
- [good instruction blog](http://www.sitepoint.com/a-look-at-orientdb-the-graph-document-nosql/)
- install
```
download community version say, orientdb-community-2.0.9.tar.gz
tar -zxvf orientdb-community-2.0.9.tar.gz
cd orientdb-community-2.0.9
cd bin
./server.sh
```
- [getting started udemy](https://www.udemy.com/orientdb-getting-started)
- [getting started documentations](http://orientdb.com/docs/last/Tutorial-Introduction-to-the-NoSQL-world.html)
  - [SQL+](http://orientdb.com/docs/last/SQL-Explain.html)
  - example query
  ```
  <select & expand>
  select * from V where name = '네이버'
  select * from (select expand(in("CeoOf")) as company_name from Company where name = '다음카카오')
  <update edge command>
  delete edge WorksAt from #12:3 to #13:2
  create edge WorksAt from #12:3 to #13:0
  <traverse>
  traverse * from #12:0 while $depth <= 2
  traverse * from #12:0 while $depth <= 3
  traverse * from #12:5 while $depth <= 1
  <update all property>
  update MemberOf set name='소속'
  create property MemberOf.name string
  <rename edge class name>
  alter class WorksAt name MemberOf
  
  ```
- [api](http://orientdb.com/docs/last/orientdb.wiki/Programming-Language-Bindings.html)
