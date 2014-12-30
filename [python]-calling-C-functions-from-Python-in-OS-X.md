- [ref1](http://csl.name/post/c-functions-python/)
- [ref2](https://github.com/Homebrew/homebrew-python/issues/113)
- 그러나, 여전히 아래와 같은 문제는 해결 못하고 있음
```python
  - libpacx는 c로 개발된 모듈을 python에서 사용 가능하도록 만든 c extension이다. 
    : 다른 platform에서는 정상 동작
  - import
    sys.path.append('.libs')
    import libpacx as pacx
    ....
  - libpacx.dylib을 libpacx.so로 rename한 다음에 import하면 segmentation fault가 발생한다. 
    관련된 내용을 찾아봐도 해결이 힘든 상황.
  - otool -L
  libpacx.dylib:
	/Users/Nandaro/Desktop/develop/ac_x-1.0.0/install/lib/libpacx.dylib (compatibility version 0.0.0, current version 0.0.0)
	/System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.6)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1213.0.0)
  - python2.7 ac_test.py
    Fatal Python error: PyThreadState_Get: no current thread
    Abort trap: 6
  - call stacks
    Thread 0 Crashed:: Dispatch queue: com.apple.main-thread
    0   libsystem_kernel.dylib        	0x00007fff8bba3282 __pthread_kill + 10
    1   libsystem_c.dylib             	0x00007fff8d9ddb73 abort + 129
    2   org.python.python             	0x0000000102922a57 Py_FatalError + 49
    3   org.python.python             	0x0000000102921f39 PyThreadState_Get + 28
    4   org.python.python             	0x000000010291ed96 Py_InitModule4_64 + 62
    5   libpacx.dylib                 	0x00000001006f0e56 initlibpacx + 54 (pacx.c:400)
    ....
```
- 혹시나 해서 ctypes를 사용해 봤지만
```python
  import ctypes
  pacx = ctypes.cdll.LoadLibrary(".libs/libpacx.dylib")
  ...
  aho = pacx.Index() 
  <-- 이 부분에서 'AttributeError: dlsym(0x100355480, Index): symbol not found' 오류가 발생
      어째서 symbol을 못찾는걸까? 
```
- 드디어 찾은 해결책
```python
  - 문제의 힌트는 otool -L 결과에 있었다. 
    /System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.6)
  - 뭔가 이상하다. 어째서 버전이 다를까? 
  - 그래서 python 2.7.9 버전을 새롭게 설치해봤다. 설치 방법은 좀 까다롭긴 하지만 못할 정도는 아니다. 
    http://wolfpaulus.com/jounal/mac/installing_python_osx/
  - 설치 이후 python c extention을 import하면 정상동작
    libpacx.dylib:
	/Users/Nandaro/Desktop/develop/ac_x/trunk/install/lib/libpacx.dylib (compatibility version 0.0.0, current version 0.0.0)
	/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1213.0.0)
  - 그렇지만 위 otool -L 결과에서 
    ls: /Library/Frameworks/Python.framework/Versions/2.7/Python: No such file or directory
    해당 파일이 없다고 하는 것은 설치 단계에서 '/Library/...'를 '/System/Library/...'로 변경했기 때문인데
    그럼에도 불구하고 실행에는 별 문제가 없음
```