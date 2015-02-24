- [Deep C](http://www.slideshare.net/gigabite1/deep-c-programming)

- question 1
```c
int main()
{
    int a = 42;
    printf("%d\n",a);
}
```
- answer 1
  - '#include <stdio.h>'가 없어도 C 컴파일러는 compile,link 가능. 하지만 C++의 경우는 모든 함수에 대한 명시적 원형을 요구하기 때문에 reject
  - C 컴파일러는 묵시적으로 printf()를 선언해서 끼워넣는데, standard library와 링킹할때 printf를 찾고 그 이름이 같기 때문에 실행가능한 것이다.
  - 물론 warning이 있을 수 있음
  ```bash
  gcc 4.4.6
  test.c: In function ‘main’:
  test.c:4: warning: implicit declaration of function ‘printf’
  test.c:4: warning: incompatible implicit declaration of built-in function ‘printf’
  test.c:5: warning: control reaches end of non-void function
  ```
  - return 값이 명시적으로 존재하지 않지만, C99의 경우 보통 runtime environment에서 'success'를 표시하는 값으로 리턴. ANSI C의 경우는 undefined. 보통 return은 register에 있는 값을 리턴하는데, printf의 리턴값은 화면에 찍은 문자의 개수이므로 register에 '3'이 남고 이것이 리턴되도 놀랄일은 아니다. (하지만, 현재 gcc 버전으로 -std=c89로 컴파일해도 리턴값이 3이 되는 것을 보기는 힘들다)
  ```c
  printf("%d\n",printf("%d\n",a));
  ```
  - 'int main()'은 'int main(void)'로 기술하는 것이 standard(즉, argument가 없음). 'int main()'은 몇개의 argument가 와도 상관없다는 의미. 하지만, 큰 문제는 없다.

- question 2
```c
#include <stdio.h>
void foo(void)
{
    static int a = 3;
    ++a;
    printf("%d\n",a);
}

int main(void)
{
    foo();
    foo();
    foo();
}
```
- answer 2
  - '4,5,6'
  - function 내부의 static variable 'a'는 딱 한번 초기화된다(initialized). 따라서, 해당 이름으로 다시 참조되는 경우, 이전에 할당된 값이 있으므로 그것을 1 증가시킴. 또한 'a'의 scope는 foo()의 내부로 한정된다. main()에서는 볼 수 없음. 

- question 3
```c
#include <stdio.h>
void foo(void)
{
    static int a;
    ++a;
    printf("%d\n",a);
}

int main(void)
{
    foo();
    foo();
    foo();
}
```
- answer 3
  - '1,2,3'
