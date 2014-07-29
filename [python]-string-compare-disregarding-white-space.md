[reference 1](https://groups.google.com/forum/#!topic/comp.lang.python/Ktj66cwy4zM)  
[reference 2](http://dryice.name/blog/python/compare-strings-disregarding-whitespace-without-re/)

흥미로운 내용이다. `python`에서 두 문자열을 비교할때, `whitespace`를 무시하고 비교하는 방법

#### using `string.translate`

```python

import string
NULL = string.maketrans("","")
WHITE = string.whitespace
WHITE_MAP = dict.fromkeys(ord(c) for c in WHITE)

def compare(a,b):
     """
     Compare two base strings, disregarding whitespace
     """
     # unicode의 경우
     if isinstance(a, unicode):
         astrip = a.translate(WHITE_MAP)
     # unicode가 아닌 경우
     else:
         astrip = a.translate(NULL, WHITE)
     if isinstance(b, unicode):
         bstrip = b.translate(WHITE_MAP)
     else:
         bstrip = b.translate(NULL, WHITE)
     return astrip == bstrip
``` 

* 참고 : [dict.fromkeys()](http://www.tutorialspoint.com/python/dictionary_fromkeys.htm)

#### using `split()`

```python

def compare(a,b):
    return a.split() == b.split()

```

* translate()를 사용하는 방법과 비교하면 unicode일때나 아닐때나 동일하게 동작하는 split()방법이 더 깔끔해보인다. 

#### using `re`

```python

import re
def compare(a, b):
    """
    Compare two base strings, disregarding whitespace
    """
    return re.sub("\s*", "", a) == re.sub("\s*", "", b)

``` 

* 참고로 여러개의 공백을 하나로 `normalize`한 다음 비교하는 방법은 아래와 같다. 

```python

def compare(a, b):
    """
    Compare two base strings, normalizing whitespace
    """
    return re.sub("\s*", " ", a) == re.sub("\s*", " ", b)

```

#### string.translate, split, re.sub 처리 속도 테스트

* 단순 비교를 위해서, utf8 string, whitespace는 `공백`만 있다고 가정하자. 

```python

#!/usr/bin/env python
#-*- coding: utf8 -*-

import os
import sys
import re
from   optparse import OptionParser
import time
import string
import timeit

# --verbose
VERBOSE = 0

NULL  = string.maketrans("","")
WHITE = string.whitespace
WHITE_MAP = dict.fromkeys(ord(c) for c in WHITE)

a = "ab cd ef"
b = "a b c d e f"

def compare_translate(a,b):
    """
    Compare two base strings, disregarding whitespace
    """
    # unicode의 경우
    if isinstance(a, unicode):
        astrip = a.translate(WHITE_MAP)
    # unicode가 아닌 경우
    else:
        astrip = a.translate(NULL, WHITE)
    if isinstance(b, unicode):
        bstrip = b.translate(WHITE_MAP)
    else:
        bstrip = b.translate(NULL, WHITE)
    return astrip == bstrip

def compare_translate_utf8(a,b):
    """
    Compare two base strings, disregarding whitespace
    """
    return a.translate(NULL, WHITE) == b.translate(NULL, WHITE)

def compare_split(a,b):
    return a.split() == b.split()

def compare_re(a, b):
    """
    Compare two base strings, disregarding whitespace
    """
    return re.sub("\s*", "", a) == re.sub("\s*", "", b)

def compare_replace(a, b):
    return a.replace(" ","") == b.replace(" ","")

if __name__ == '__main__':

    parser = OptionParser()
    parser.add_option("--verbose", action="store_const", const=1, dest="verbose", help="verbose mode")
    (options, args) = parser.parse_args()

    if options.verbose == 1 : VERBOSE = 1

    startTime = time.time()

    t = timeit.Timer(stmt="test.compare_translate_utf8(test.a,test.b)", setup="import test")
    print "translate : " + str(t.timeit(100000))
    t = timeit.Timer(stmt="test.compare_split(test.a,test.b)", setup="import test")
    print "split : " + str(t.timeit(100000))
    t = timeit.Timer(stmt="test.compare_re(test.a,test.b)", setup="import test")
    print "re : " + str(t.timeit(100000))
    t = timeit.Timer(stmt="test.compare_replace(test.a,test.b)", setup="import test")
    print "replace : " + str(t.timeit(100000))

```

* 실행 결과는 아래와 같다. 

> translate : 0.171314001083  
  split : 0.123250961304  
  re : 1.36332392693  
  replace : 0.144765138626  

* 결과적으로 `simple is best`