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
<create edge via select>
  create edge WorksAt from (select from Person where name="Bob") to (select from Company where name="네이버")
<select & expand>
  select * from V where name = '네이버'
  select expand(in("CeoOf")) from Company where name = '다음카카오'
    : CeoOf class type inlink에 연결된 vertex 
  select expand(in_CeoOf.out) from Company where name = '다음카카오'
    : CeoOf class type inlink의 out vertex
  select name from (select expand(out_MemberOf.in) from V where name = 'John')
    : name이 'John'인 vertex의 MemberOf edge와 연결된 vertex의 name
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
<remove property>
 update MemberOf remove name
<rename edge class name>
  http://stackoverflow.com/questions/26236442/renaming-existing-edge-relationships
  alter class WorksAt name MemberOf
  update V set out_MemberOf = out_WorksAt where out_WorksAt is not null
  update V set in_MemberOf = in_WorksAt where in_WorksAt is not null
  update V remove out_WorksAt where out_WorksAt is not null
  update V remove in_WorksAt where in_WorksAt is not null
<remove vertex>
  # 연결된 모든 out edge, 해당 edge와 연결된 vertext의 in 정보를 전부 삭제해야한다.
  # 연결된 모든 in edge, 해당 edge와 연결된 vertext의 out 정보를 전부 삭제해야한다.   
  ......
  
```
- [api](http://orientdb.com/docs/last/orientdb.wiki/Programming-Language-Bindings.html)
