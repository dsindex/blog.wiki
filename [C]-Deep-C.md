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