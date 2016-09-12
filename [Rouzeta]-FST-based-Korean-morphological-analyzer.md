- [Rouzeta](https://shleekr.github.io/)

- required
  - [foma](https://code.google.com/archive/p/foma/)
  ```
  stack full을 피하기 위해서, int_stack.c를 수정하고 다시 컴파일해야함.
  
  #define MAX_STACK 2097152*10
  #define MAX_PTR_STACK 2097152*10

  static int a[MAX_STACK];
  static int top = -1;
  ...
  ```
  - [kyfd](http://www.phontron.com/kyfd/)
    - [xerces-c](http://xerces.apache.org/xerces-c/download.cgi)
    - [OpenFST](http://www.openfst.org/twiki/bin/view/FST/WebHome)
