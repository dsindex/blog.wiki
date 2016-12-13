### example code from [How to Call C Function in C++, C++ Function in C](http://www.thegeekstuff.com/2013/01/mix-c-and-cpp/?utm_source=feedburner)

- CPPfile.h
```c++
#ifndef __CPPFILE_H
#define __CPPFILE_H

#ifdef __cplusplus
extern "C" {
#endif

void func(void);

#ifdef __cplusplus
}
#endif

#endif
```
- CPPfile.cpp
```c++
#include <iostream>
#include "CPPfile.h"

void func(void)
{
    std::cout<<"\n This is a C++ code\n";
}
```
- main.c
```c++
#include <stdio.h>
#include "CPPfile.h"

void f(void)
{
    printf("\n being used within C code\n");
}

int main(void)
{
    func();
    f();
    return 0;
}
```

- Make
```
$ g++ -c -Wall -Werror -fPIC CPPfile.cpp
$ g++ -shared -o libCPPfile.so CPPfile.o
$ nm libCPPfile.so
$ ldd libCPPfile.so
$ gcc -Wall main.c -o main -L. -lCPPfile
$ ldd main
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:.
$ ldd main
$ nm main
$ ./main
```

### example code from [Tutorial: HowTo integrate a C++ library/class into a C programm](https://www.teddy.ch/c++_library_in_c/)

- MyClass.h
```c++
1. MyClass.h
#ifndef __MYCLASS_H
#define __MYCLASS_H

class MyClass {
    private:
        int m_i;
    public:
        void int_set(int i);
        int int_get();
};

#endif
```
- MyClass.cc
```c++
#include "MyClass.h"

void MyClass::int_set(int i) {
    m_i = i;
}

int MyClass::int_get() {
    return m_i;
}
```
- MyMain_c++.cc
```c++
#include "MyClass.h"
#include <iostream>

using namespace std;

int main(int argc, char* argv[]) {
    MyClass *c = new MyClass();
    c->int_set(3);
    cout << c->int_get() << endl;
    delete c;
    return 0;
}
```
- Make(1)
```
$ g++ -c -Wall -fPIC MyClass.cc -o MyClass.o
$ g++ -c -Wall -fPIC MyMain_c++.cc -o MyMain_c++.o
$ g++ MyMain_c++.o MyClass.o -o MyMain_c++
$ ldd MyMain_c++
$ nm MyMain_c++
$ ./MyMain_c++

# we can generate a library
$ g++ -shared -o libMyClass.so MyClass.o
$  g++ MyMain_c++.o MyClass.o -o MyMain_c++ -L. -lMyClass
$ ldd MyMain_c++
$ ./MyMain_c++
```
- MyWrapper.h
```c++
#ifndef __MYWRAPPER_H
#define __MYWRAPPER_H

#ifdef __cplusplus
extern "C" {
#endif

typedef struct MyClass MyClass;

MyClass* newMyClass();

void MyClass_int_set(MyClass* v, int i);

int MyClass_int_get(MyClass* v);

void deleteMyClass(MyClass* v);

#ifdef __cplusplus
}
#endif

#endif
```
- MyWrapper.cc
```c++
#include "MyClass.h"
#include "MyWrapper.h"

MyClass* newMyClass() {
    return new MyClass();
}

void MyClass_int_set(MyClass* v, int i) {
    v->int_set(i);
}

int MyClass_int_get(MyClass* v) {
    return v->int_get();
}

void deleteMyClass(MyClass* v) {
    delete v;
}
```
- MyMain_c.c
```c
#include "MyWrapper.h"
#include <stdio.h>

int main(int argc, char* argv[]) {
    struct MyClass* c = newMyClass();
    MyClass_int_set(c, 3);
    printf("%i\n", MyClass_int_get(c));
    deleteMyClass(c);
    return 0;
}
```
- Make(2)
```
$ g++ -c -Wall -fPIC MyWrapper.cc -o MyWrapper.o
$ nm MyWrapper.o
$ gcc -c -Wall -fPIC MyMain_c.c -o MyMain_c.o
$ g++ MyMain_c.o MyWrapper.o MyClass.o -o MyMain_c
$ ldd MyMain_c
$ nm MyMain_c
$ ./MyMain_c
 
$ gcc MyMain_c.o MyWrapper.o MyClass.o -o MyMain_c

# linking failure using gcc
# how can we link with gcc? just use shared library!

$ g++ -shared -o libMyWrapper.so MyWrapper.o MyClass.o
$ nm libMyWrapper.so
$ ldd libMyWrapper.so
$ gcc MyMain_c.o -o MyMain_c -L. -lMyWrapper
$ ldd MyMain_c
$ ./MyMain_c

# or
$ g++ -shared -o libMyWrapper.so MyWrapper.o -L. -lMyClass
$ ldd libMyWrapper.so
$ gcc MyMain_c.o -o MyMain_c -L. -lMyWrapper
$ ldd MyMain_c
$ ./MyMain_c

```
- as you see, create a dynamic library for using gcc!!
- if you want to distribute a dynamic library(c++) which can be integrated into c++ or c, then
  - create a dynamic library including c wrapper
  - inform two kind of header files
    - c++ header
    - c header(wrapper)

### other examples
- [re2](https://github.com/google/re2) -> [cre2](https://github.com/marcomaggi/cre2)
- [kyfd](https://github.com/dsindex/kyfd) -> [ckyfd](https://github.com/dsindex/ckyfd)