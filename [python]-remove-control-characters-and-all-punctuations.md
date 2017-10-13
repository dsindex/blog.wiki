- [reference 1](http://stackoverflow.com/a/19016117/2289445)  
- [reference 2](http://stackoverflow.com/questions/265960/best-way-to-strip-punctuation-from-a-string-in-python)  
- [General Category Values](http://www.unicode.org/reports/tr44/#GC_Values_Table)  

```python

#!/usr/bin/env python
#-*- coding: utf8 -*-

from   unicodedata import category 

s = s.decode('utf-8')
s = ''.join(ch for ch in s if category(ch)[0] != 'C')
s = ''.join(ch for ch in s if category(ch)[0] != 'P')
    
```

- [remove non-breaking spaces](https://stackoverflow.com/questions/2594810/removing-non-breaking-spaces-from-strings-using-python)
  - [vi editor hex-mode](http://jellypig.tistory.com/entry/Vi-editor-%EC%97%90%EC%84%9C-hex-%EB%AA%A8%EB%93%9C-%ED%8E%B8%EC%A7%91)

