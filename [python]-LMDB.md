### [LevelDB](https://github.com/dsindex/blog/wiki/%5Bpython%5D-LevelDB)에 이어서 LMDB 테스트

### References
  - [site](http://symas.com/mdb/)
  - [source](https://gitorious.org/mdb/mdb/source/9a8eb95674c7b500cfe5f44d03493ff76c9fc0c1:)
  - [python binding](https://github.com/dw/py-lmdb/)
  - [python binding documentation](http://lmdb.readthedocs.org/en/release/)
  - [append only btree](http://www.bzero.se/ldapd/btree.html)

### Motivation
  - 현재까지 테스트해본 Berkeley DB, LevelDB 등은 random search의 경우 disk i/o가 bottle neck
  - random search 속도를 높이려면 데이터가 전부 메모리에 올라가는 것이 best
  - 불가능하다면, memory map을 사용하는 라이브러리가 있는지 찾아보자. 
  - 이런 과정에서 발견한 것이 LMDB 

### Test
  - make db
    - 입력파일의 사이즈가 15G이므로 map_size를 아주 크게 잡아야한다.
    ```
    대략 (입력파일사이즈) * 1.5 = 22.5 -> 24G
    ```
    - map_size = 24*(1024**3) = 24G
    - 시간 : 3430s = 173084 line / sec
    - db files
    ```
    20G 2014-11-18 15:49 meta.db
    ```
  - search db
    - 시간 : 