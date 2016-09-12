- [Rouzeta](https://shleekr.github.io/)

- 필요한 패키지
  - [foma](https://code.google.com/archive/p/foma/)
  ```
  * stack full을 피하기 위해서, int_stack.c를 수정하고 다시 컴파일해야함.
  $ cd foma-0.9.18
  $ vi int_stack.c
  ...
  #define MAX_STACK 2097152*10
  #define MAX_PTR_STACK 2097152*10

  static int a[MAX_STACK];
  static int top = -1;
  ...
  $ make ; sudo make install
  ```
  - [xerces-c](http://xerces.apache.org/xerces-c/download.cgi)
  ```
  $ cd xerces-c-3.1.4
  $ ./configure ; make ; sudo make install
  ```
  - [OpenFST](http://www.openfst.org/twiki/bin/view/FST/WebHome)
  ```
  $ openfst-1.5.4
  $ ./configure ; make ; sudo make install
  ```
  - [kyfd](http://www.phontron.com/kyfd/)
  ```
  $ cd kyfd-0.0.5
  $ ./configure CXXFLAGS='-g -O2 -std=c++11' ; make ; sudo make install
  # make 오류가 발생, 'no member named Final', 'no member named Priority'
  # 관련 이슈, https://github.com/neubig/kyfd/issues/1
  ```

- kyfd 설치 문제로 tagger 테스트는 하지 못했지만, 형태소분석 단계까지는 확인해볼 수 있음.
```
$ cd KFST/Rouzeta
$ forma
foma[0]: source kormoran.script
....
defined AlternationRules: 26.7 MB. 360257 states, 1750440 arcs, Cyclic.
defined SingleWordPhrase: 42.9 MB. 127415 states, 2797946 arcs, Cyclic.
defined Delim: 202 bytes. 2 states, 1 arc, 1 path.
defined NormalizeDelim: 364 bytes. 2 states, 4 arcs, Cyclic.
defined WPWithMark: 42.9 MB. 127417 states, 2798456 arcs, Cyclic.
defined SentenceWithMark: 42.9 MB. 127417 states, 2798457 arcs, Cyclic.
defined DeleteMarkUp: 376 bytes. 1 state, 3 arcs, Cyclic.
defined DeleteMarkDown: 376 bytes. 1 state, 3 arcs, Cyclic.
defined Sentence: 43.0 MB. 127416 states, 2806708 arcs, Cyclic.
43.0 MB. 127416 states, 2806708 arcs, Cyclic.
foma[1]: up
apply up> 형태소분석은
형태소/nc분석/nc은/nc
형태소/nc분석/nc은/pt
형태소/nc분/nc석/nc은/nc
형태소/nc분/nc석/nc은/pt
....
```