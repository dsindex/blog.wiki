### GIL(Global Interpreter Lock)
  - [Understanding GIL](http://www.dabeaz.com/python/UnderstandingGIL.pdf)
    - [Interactive Python Thread Visualization](http://www.dabeaz.com/GIL/gilvis/index.html)
  - [파이썬 GIL 깊숙히!(상)](http://openlook.org/wp/cb-1136/)

#### Releasing GIL in C extensions
  - [reference 1](https://www.safaribooksonline.com/library/view/python-cookbook-3rd/9781449357337/ch15s07.html)
  - [reference 2](https://docs.python.org/2/c-api/init.html#thread-state-and-the-global-interpreter-lock)

### Notes
  -  내용을 읽어보면 알겠지만, python의 `threading`을 사용해서 멀티쓰레드를 생성하면 실제로 thread들이 생성되고 실행되기는 한다. 하지만, GIL로 인해서 코어는 여러개지만 한순간 하나의 thread만 동작이 가능하다. 예외적으로 I/O operation을 호출할때는 lock을 release하는데, 이때 다른 thread가 동작하게되면 순간적이긴 하지만 두개의 thread가 동시에 동작하는 것처럼 보인다.(I/O도 일을 하긴 하는 것이니까) 물론, I/O는 python 코드가 아니므로 interpreter 입장에서는 동시에 실행되는 것은 아니지만, 전체적인 관점에서 그렇다는 얘기다. 따라서, I/O 연산이 많은 부분을 차지하는 경우 threading을 사용하면 효과를 볼 수 있다. CPU-bound 연산인 경우는 오히려 thread를 사용 안하는 경우가 더 빠르겠지만...
  - 나의 경우 C로 개발된 라이브러리를 python extension으로 만들어서 사용하는 경우가 많은데, 라이브러리 자체에 thread-safty가 보장되지 않는 경우 multi-threading 실행하는 경우 어떻게 될까?
