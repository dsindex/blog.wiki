- references
  - [How to Call C Function in C++, C++ Function in C](http://www.thegeekstuff.com/2013/01/mix-c-and-cpp/?utm_source=feedburner)
  - [Tutorial: HowTo integrate a C++ library/class into a C programm](https://www.teddy.ch/c++_library_in_c/)

- basic example code from [a reference](http://www.thegeekstuff.com/2013/01/mix-c-and-cpp/?utm_source=feedburner)
```c++
1. CPPfile.h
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

2. CPPfile.cpp
#include <iostream>
#include "CPPfile.h"

void func(void)
{
    std::cout<<"\n This is a C++ code\n";
}

3. main.c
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

4. Make
$ g++ -c -Wall -Werror -fPIC CPPfile.cpp
$ g++ -shared -o libCPPfile.so CPPfile.o
$ nm libCPPfile.so
$ gcc -Wall main.c -o main -L. -lCPPfile
$ ldd main
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:.
$ ldd main
$ nm main
$ ./main

```

- other examples
  - [re2](https://github.com/google/re2) -> [cre2](https://github.com/marcomaggi/cre2)
  - [kyfd](https://github.com/dsindex/kyfd) -> [ckyfd](https://github.com/dsindex/ckyfd)