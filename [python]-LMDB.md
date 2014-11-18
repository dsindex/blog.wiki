### [LevelDB](https://github.com/dsindex/blog/wiki/%5Bpython%5D-LevelDB)에 이어서 LMDB 테스트

### References
  - [site](http://symas.com/mdb/)
  - [source](https://gitorious.org/mdb/mdb/source/9a8eb95674c7b500cfe5f44d03493ff76c9fc0c1:)
  - [python binding](https://github.com/dw/py-lmdb/)
  - [python binding documentation](http://lmdb.readthedocs.org/en/release/)

### Test
  - make db
    - 입력파일의 사이즈가 15G이므로 map_size를 아주 크게 잡아야한다.
    - map_size = 24*(1024**3) = 24G
    - 시간 : 
    - db files
  - search db
    - 시간 : 