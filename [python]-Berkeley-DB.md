### Experiments
  - 15G, 593678766 line, key-value 파일로 테스트 진행
  - key는 대량의 text에서 추출한 어절 bigram, value는 빈도수
  - cache size : 512M
  - DB_INIT_MPOOL flag
  - make bdb
    - 빌드 시간 : XXX
    - 최대 메모리 사용량 : VIR 721M, RES 548M, SHR 544M
    - bdb files in env directory
```
21G 2014-11-13 18:48 bigram.bdb
512M 2014-11-13 18:48 __db.003
29M 2014-11-13 18:48 __db.002
2014-11-13 18:48 __db.001
```
  - search bdb
    - 입력 파일을 가지고 다시 탐색하는데 걸리는 시간 : YYY
    - 최대 메모리 사용량 : ZZZ

### reference
  - https://www.jcea.es/programacion/pybsddb.htm
  - https://www.jcea.es/programacion/pybsddb_doc/dbenv.html

## install Berkely DB 6.1.x and python bindings
```
download 'db-6.1.19.gz' and install

$ pip install bsddb3 

you are linking a Berkeley DB version licensed under AGPL3 or have a commercial license. 
AGPL3 is a strong copyleft license and derivative works must be equivalently licensed. You have two choices: 

 1. If your code is AGPL3 or you have a commercial Berkeley DB license from Oracle, please, define the environment variable 'YES_I_HAVE_THE_RIGHT_TO_USE_THIS_BERKELEY_DB_VERSION' to any value, and try to install this python library again. 

 2. In any other case, you have to link to a previous version of Berkeley DB. Remove Berlekey DB version 6.x and let this python library try to locate an older version of the Berkeley DB library in your system. Alternatively, you can define the environment variable 'BERKELEYDB_DIR', or 'BERKELEYDB_INCDIR' and 'BERKELEYDB_LIBDIR', with the path of the Berkeley DB you want to use and try to install this python library again. 

$ export YES_I_HAVE_THE_RIGHT_TO_USE_THIS_BERKELEY_DB_VERSION=1
```

### make db
```python


```  

### search db
```python

```