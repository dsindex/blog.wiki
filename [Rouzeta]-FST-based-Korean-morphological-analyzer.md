- [Rouzeta](https://shleekr.github.io/)

- required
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
  ```