[reference](http://stackoverflow.com/a/3472905)

특정 WEB API에 대량의 쿼리를 던져서 결과를 받아올 경우,  `multi-threading`이나 `multi-processing`을 사용해서 구현할수 있다. 아래 코드는 위 링크의 것을 약간 수정한 버전이다.  

`python`의 `Global Interpreter Lock`때문에 threading을 가지고 구현한 버전은 사실상 `single thread`로 동작하게 된다. 따라서, 거의 코드변경 없이 `multiprocessing`을 사용하는 것이 좋다. multiprocessing의 코딩 스타일은 threading을 사용할때와 거의 동일하고 내부적으로 process를 이용해서 GIL을 극복했다. process간 데이터 교환/상태 공유는 (예를 들어서, args에 있는 parameter가 어떻게 다른 process에 전달되는가?) 다음과 같은 것들을 사용한다.[^1]
[^1]: https://docs.python.org/2/library/multiprocessing.html 

* 데이터의 교환
  - queue(Queue), pipe(Pipe), 
* 상태의 공유 
  - shared memory(Value, Array), server process(Manager) 

하지만, 단순히 참조되는 python object인 경우는 args에 그냥 전달만 하면 된다. (아래 코드에서  args = (entry, queue)에서 entry는 참조만 하는 입력이고 queue는 출력용 thread-safe queue)[^2]
[^2]: fork()를 사용하면 부모 프로세스의 모든 것은 자식 프로세스에 복사되므로 그냥 참조가능하다.

multiprocessing을 이용해서 fetching url을 구현할 때, url을 가져오는 속도 자체가 매우 빠르다면 process를 생성하는 것 자체가 overhead로 작용한다. 따라서, 가벼운 연산인 경우 굳이 multiprocessing을 이용할 필요는 없다. 

1. multi-threading

```python
import os
import sys
from   optparse import OptionParser
import urllib
import urllib2
import threading
import Queue
import time

API = "http://XXX/api/"

def fetch_url(entry, queue) :
    url = entry['url']
    data = entry['data']
    ret = urllib2.urlopen(url).read()
    queue.put(ret)
    
def fetch_parallel(urls_to_load) :
    queue = Queue.Queue()
    threads = [ threading.Thread(target=fetch_url, args=(entry,queue)) for entry in urls_to_load ]

    range  = 100
    iter   = len(threads) / range
    remainder = len(threads) % range
    for idx in xrange(iter) :
        begin = range * idx
        end   = range * (idx + 1)
        for t in threads[begin:end] :
            t.start()
        for t in threads[begin:end] :
            t.join()
    if remainder != 0 :
        for t in threads[end:end+remainder] :
            t.start()
        for t in threads[end:end+remainder] :
            t.join()

    return queue

if __name__ == '__main__' :

    parser = OptionParser()
    parser.add_option("--verbose", action="store_const", const=1, dest="verbose", help="verbose mode")
    (options, args) = parser.parse_args()

    if options.verbose == 1 : VERBOSE = 1

    urls_to_load = []

    for line in sys.stdin :
        line = line.strip()
        if not line : continue
        try : [query,freq] = line.split('\t',1)
        except : continue

        param = { 'q':query }
        param = urllib.urlencode(param)
        url   = API + '?' + param
        entry = { 'url':url, 'data':line }
        urls_to_load.append(entry)

    queue = fetch_parallel(urls_to_load)

    while not queue.empty() :
        entry = queue.get()
        print entry
```

2. multi-processing

```python
import os
import sys
from   optparse import OptionParser
import urllib
import urllib2
from    multiprocessing import Process, Queue
import time

API = "http://XXX/api/"

def fetch_url(entry, queue) :
    url = entry['url']
    data = entry['data']
    ret = urllib2.urlopen(url).read()
    queue.put(ret)
    
def fetch_parallel(urls_to_load) :
    queue = Queue()
    processes = [ Process(target=fetch_url, args=(entry,queue)) for entry in urls_to_load ]

    range  = 100
    iter   = len(processes) / range
    remainder = len(processes) % range
    for idx in xrange(iter) :
        begin = range * idx
        end   = range * (idx + 1)
        for t in processes[begin:end] :
            t.start()
        for t in processes[begin:end] :
            t.join()
    if remainder != 0 :
        for t in processes[end:end+remainder] :
            t.start()
        for t in processes[end:end+remainder] :
            t.join()

    return queue

if __name__ == '__main__' :

    parser = OptionParser()
    parser.add_option("--verbose", action="store_const", const=1, dest="verbose", help="verbose mode")
    (options, args) = parser.parse_args()

    if options.verbose == 1 : VERBOSE = 1

    urls_to_load = []

    for line in sys.stdin :
        line = line.strip()
        if not line : continue
        try : [query,freq] = line.split('\t',1)
        except : continue

        param = { 'q':query }
        param = urllib.urlencode(param)
        url   = API + '?' + param
        entry = { 'url':url, 'data':line }
        urls_to_load.append(entry)

    queue = fetch_parallel(urls_to_load)

    while not queue.empty() :
        entry = queue.get()
        print entry
```

