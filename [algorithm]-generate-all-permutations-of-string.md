### permutation and combination

- 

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


