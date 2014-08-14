데이터의 컬럼이 아래와 같이 있다고 하자. 

```  
a b c d e
------------
1 2 3 4 5
3 4 5 8 9
2 3 4 9 8
.....
```

* 위 데이터를 (a,b)로 `GROUP BY`하고 해당 data chunk에 대해서만 streaming으로 처리 
  - (a,b)로 'GROUP BY'하면 기본적으로 `reduce phase`로 넘어간다. 이 말은 데이터가 (a,b)를 key값으로 사용해서 `shuffle`된다는 뜻이다. 
  - 따라서, 'GROUP BY'이후 STREAMING 처리를 하면 같은 key값을 가지는 데이터는 반드시 해당 STREAMING 프로그램의 입력으로 들어가게 된다. 

```pig
define proc1 `$progname1` ship('$progpath1');
A = LOAD '$input' USING PigStorage('\t') AS (a,b,c,d,e)
B = GROUP A BY (a,b);
C = STREAM B THROUGH proc1;
...
``` 