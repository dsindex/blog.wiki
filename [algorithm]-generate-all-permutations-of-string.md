### permutation and combination

- 순열과 조합 문제는 기본적으로 slot을 채우는 개념으로 접근해야 이해하기 편하다.
  - 예를 들면, n개의 숫자에서 r개 뽑아서 나열하는 경우의 수를 생각해보자.
  - r개의 slot이 있고, 각각의 slot에 n개의 가능한 선택이 있으므로, n * n * ... *n=n^r
    - 대표적 문제 : 8bit로 표현 가능한 숫자의 범위, 2^8
  - 그런데, 이와 같이 앞쪽 slot에서 채운 숫자를 다시 뽑을 수 있는 경우가 아니라 다른 숫자를 뽑아야만 한다면 어떨까?
    - 첫번째 slot에서는 n가지 선택 가능, 두번째 slot에서는 (n-1)가지 선택 가능... 이런 식이므로 n * (n-1) * (n-2) * ... * (n-(r-1))
    - 즉, n!/(n-r)!
  - 조합의 경우는 어떨까? 즉, n개에서 순서에 무관하게 r개를 뽑는 경우의 수는?
    - 순열의 결과물에서 slot size가 r이므로 r!개는 항상 그룹으로 묶일 수 있다. 즉, 이 사이즈로 나눌 수 있다는 말이다.
    - 따라서, n!/((n-r)! * r!)

- 문자열의 모든 permutation은 recursion을 이용해서 출력 할 수 있다. [설명](https://www.geeksforgeeks.org/write-a-c-program-to-print-all-permutations-of-a-given-string/amp/)
  - 이 방법의 time complexity : O(n * n!)
  - 왜냐하면, 모든 가능한 경우의 수 자체가 n!이고 개별 문자열 print에 n이 소모되기 때문이다. 

### generate permulations

```python
#!/usr/bin/env python
#-*- coding: utf8 -*-

import os
import sys
import re
from   optparse import OptionParser

VERBOSE = 0

def swap(eoj_list, x, y) :
    temp = eoj_list[x]
    eoj_list[x] = eoj_list[y]
    eoj_list[y] = temp

'''
algorithm form http://www.geeksforgeeks.org/write-a-c-program-to-print-all-permutations-of-a-given-string/
'''
def permute(eoj_list, i, n, ret) :
    if i == n :
        ret.append(' '.join(eoj_list))
    else :
        for j in xrange(i,n+1) :
            swap(eoj_list, i, j)
            permute(eoj_list, i+1, n, ret)
            swap(eoj_list, i, j) # backtrack

if __name__ == '__main__':

    parser = OptionParser()
    parser.add_option("--verbose", action="store_const", const=1, dest="verbose", help="verbose mode")
    (options, args) = parser.parse_args()

    if options.verbose == 1 : VERBOSE = 1

    while 1:
        try:
            line = sys.stdin.readline()
        except KeyboardInterrupt:
            break
        if not line:
            break
        line = line.strip()
        eoj_list = line.split()
        dp = len(eoj_list)
        if dp == 1 : continue

        # 어절단위로 순서를 바꿔서 출력(recursive)
        ret = []
        permute(eoj_list, 0, dp-1, ret)
        for ext in ret :
            print ext
```
