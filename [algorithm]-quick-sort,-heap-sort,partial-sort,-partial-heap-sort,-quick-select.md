### [quick sort](http://en.wikipedia.org/wiki/Quicksort)

- quick sort의 핵심은 ``inner partition``이다.  
  추가적인 공간없이 배열을 pivot을 기준으로 두조각으로 분할.   
  ~~의외로 quick sort가 아니라 이런걸 물어보면 모른다고 하는 경우가 많다.~~  

   ```     
 function partition(list, left, right, pivotIndex)
     pivotValue := list[pivotIndex]
     swap list[pivotIndex] and list[right]  // Move pivot to end
     storeIndex := left
     for i from left to right-1
         if list[i] < pivotValue
             swap list[storeIndex] and list[i]
             increment storeIndex
     swap list[right] and list[storeIndex]  // Move pivot to its final place
     return storeIndex
   ```   
   
  left -> right-1 까지 이동하면서, list[storeIndex]에 pivotValue보다 더 작은 값을 저장하고   
  마지막에 pivotValue를 list[storeIndex] 위치에 저장하면 끝.  
 
- 이미 데이터가 정렬된 경우 최악의 성능을 보인다  
  n^2  
- best case일 때   
  n*log(n)  
  best case는 데이터가 선택된 pivot에 의해서 정확히 2등분 되는 경우이다.(현실적으로 그런 경우는 거의 불가능하다)  
  증명은 [이 문서](http://glocalit.skhu.ac.kr/~mckim1/Lecture/DS/dna/class08/class08_05.html)를 참고  

- 기본적으로 recursive 방식이므로 stack의 depth와 크기가 매우 커질 가능성이 있다.  
  space complexity  
  log(n)  

### [heap sort](http://en.wikipedia.org/wiki/Heapsort)

- heap sort의 핵심은 ``heapify``, ``shiftDown``(or ``shiftUp``) [animation](http://en.wikipedia.org/wiki/Heapsort#mediaviewer/File:Heapsort-example.gif)을 보면 금방 이해할 수 있다.   
- [min-max heap에 대한 그림 설명](http://blog.nextcube.pe.kr/191)   
- [shiftDown과 shiftUp의 time complexity에 대해서](http://stackoverflow.com/questions/13025163/why-siftdown-is-better-than-siftup-in-heapify)    
- worst/average time complexity  
  n*log(n)  
- 어째서 n*log(n)인가? [1][1], [2][2], [3][3]
  [1]: http://cs.stackexchange.com/a/4579  
  [2]: http://www.quora.com/How-does-Heapsort-take-O-nlogn-time  
  [3]: http://en.wikipedia.org/wiki/Stirling's_approximation       
- quick sort는 space complexity가 log(n)인데 비해서 heap sort는 추가적인 공간 없이 배열에서 swap 연산으로 정렬  
  [in-place 알고리즘](http://en.wikipedia.org/wiki/In-place_algorithm)    
  heap을 만들때는 largest value가 root에 있지만, 만든 이후 배열의 마지막으로 보내면   
  가장 마지막 원소가 largest value가 된다. 즉, 배열은 heap 영역과 sorted 영역으로 구분된다.   
- 기본적으로 recursive 방식이 아니다.  
