스키마 생성시 [이와 같은 오류](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#newwindow=1&q=mysql%20Specified%20key%20was%20too%20long%3B%20max%20key%20length%20is%20767%20bytes)가 생기는 경우가 있다.   

> 이때는 UNIQ 조건이 걸린 필드에서 varchar(256)을 varchar(255)로 바꿔본다.  