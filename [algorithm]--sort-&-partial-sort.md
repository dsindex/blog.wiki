### [quick sort](http://en.wikipedia.org/wiki/Quicksort)

- quick sort의 핵심은 ``inner partition``이다.  
  추가적인 공간없이 배열을 pivot을 기준으로 두조각으로 분할.   
  ~~의외로 quick sort가 아니라 이런걸 물어보면 모른다고 하는 경우가 많다.~~  

  ```c++      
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
   
  left -> right-1 까지 이동하면서, list[storeIndex]에 pivotValue보다 더 작은 값을 저장하고 마지막에 pivotValue를 list[storeIndex] 위치에 저장하면 끝.  

   ```
   예를 들면, list = '45312'
   pivotIndex = 2
   partition(list, 0, 4, 2)
   '45312'
   left = 0, right = 4, pivotIndex = 2
   pivotValue = 3
   pivotIndex와 right를 swap '45213'
   storeIndex = 0
   for i from 0 to 3 루프를 시작
     list[i]와 pivotValue를 비교
     list[0]=4 > pivotValue=3, do nothing, '45213'
     list[1]=5 > pivotValue=3, do nothing, '45213'
     list[2]=2 < pivotValue=3, swap(list[storeIndex], list[2]), '25413', storeIndex=1
     list[3]=1 < pivotValue=3, swap(list[storeIndex], list[3]), '21453', storeIndex=2
   swap(list[storeIndex], list[right]), '21345'
   여기까지 오면 결국 '3'보다 작은 값들은 앞쪽으로 이동하고 큰 값들은 뒤쪽으로 이동한다는 것을 알 수 있다.
   즉, '3'은 전체 리스트에서 storeIndex번째(0-based)로 큰 값이 된다.
   이런 정보는 아래쪽에 quick select 알고리즘의 핵심 아이디어로 활용된다.  
   ```
 
- worst time complexity

  > n^2  

    : 데이터가 이미 정렬된 경우 최악의 성능을 보인다. 이 상태에서 가장 왼쪽을 pivot으로 선택하면, 리스트 파티션은 1:n-1이 되고 다시 n-1에 대해서 동일하게 진행하면, 파티션에 의해서 로그 스케일로 줄어드는 효과가 없어지기 때문이다.

- average/best time complexity  

  > n*log(n)    
  
  best case는 데이터가 선택된 pivot에 의해서 정확히 2등분 되는 경우이다.(현실적으로 그런 경우는 거의 불가능하다)  
  증명은 [이 문서](http://glocalit.skhu.ac.kr/~mckim1/Lecture/DS/dna/class08/class08_05.html)를 참고.
  또다른 [time complexity 설명](https://www.khanacademy.org/computing/computer-science/algorithms/quick-sort/a/analysis-of-quicksort).
  간단하게 생각하면 partition이 나눠지더라고 stack tree의 같은 depth는 O(n)만큼 연산을 해야하고, tree의 depth는 O(log(n))이라서, 곱을 하면 n*log(n)만큼 필요하다.

- 기본적으로 recursive 방식이므로 stack의 depth와 크기가 매우 커질 가능성이 있다.  
  
- space complexity  

  > log(n)  


### [heap sort](http://en.wikipedia.org/wiki/Heapsort)

- heap sort의 핵심은 ``heapify``, ``shiftDown``(or ``shiftUp``) [animation](http://en.wikipedia.org/wiki/Heapsort#mediaviewer/File:Heapsort-example.gif)을 보면 금방 이해할 수 있다.   
- [shiftDown과 shiftUp의 time complexity에 대해서](http://stackoverflow.com/questions/13025163/why-siftdown-is-better-than-siftup-in-heapify)    
- worst/average/best time complexity  

  > n*log(n)  

- 어째서 n*log(n)인가?
  [1](http://cs.stackexchange.com/a/4579)
  [2](http://www.quora.com/How-does-Heapsort-take-O-nlogn-time)
  [3](http://en.wikipedia.org/wiki/Stirling's_approximation)     
- quick sort는 space complexity가 log(n)인데 비해서 heap sort는 추가적인 공간 없이 배열에서 swap 연산으로 정렬  
  [in-place 알고리즘](http://en.wikipedia.org/wiki/In-place_algorithm)    
  heap을 만들때는 largest value가 root에 있지만, 만든 이후 배열의 마지막으로 보내면 가장 마지막 원소가 largest value가 된다. 즉, 배열은 heap 영역과 sorted 영역으로 구분된다.   
- 기본적으로 recursive 방식이 아니다.
- 참고
  - [max heap](https://en.wikipedia.org/wiki/Binary_heap)
  - [tree as array](https://webdocs.cs.ualberta.ca/~holte/T26/tree-as-array.html)

### [partial sort](http://en.wikipedia.org/wiki/Partial_sorting)

- 특정 어플리케이션에서 자주 사용되는 top-k selection algorithm
    
- 결과를 저장하는 배열(bucket)이 있는 경우 대략 아래와 같이 구현할 수 있다.     
  예를 들어서 길이가 아주 긴 배열이 있을 때, 이중에서 최대값을 갖는 element 10개만 뽑고 싶은 경우가 있다. 이때, 사이즈가 10인 bucket을 하나 두고 배열을 한번 스캔하면서 원하는 결과를 얻을 수 있다.   
  배열을 스캔하면서 :   
  1) 초기 하나의 element를 bucket에 insert  
  2) 다음 element에 대해서   
     : insert시 bucket에 들어갈 위치를 binary search로 탐색  
     : 들어갈 위치를 찾으면 해당 위치에 element를 insert   
     : 이때, bucket에 대한 memory move 연산을 수행  
  bucket의 사이즈는 일반적으로 매우 작기 때문에 매우 빠르게 상위 k건을 구할 수 있다.   
  
- time complexity  

  > n * log(k) * (memory move time)  

- 결과를 저장하는 자료구조를 heap으로 할 경우 memory move 연산 없이 가능하기 때문에   

- time complexity

  > n * log(k) + k * log(k)

- streaming 상황에서 heap을 이용하는 방법에 대해, 좀 더 자세한 [설명 1](http://stevehanov.ca/blog/index.php?id=122), [설명 2](https://stackoverflow.com/a/24407610/2289445)
  1) largest k items를 위해서는 min heap을 사용. 
     heap[0]와 새로운 item을 비교해서 더 큰 경우에만 replace하고 shiftDown()응 해주면 된다.
  2) smallest k items를 위해서는 max heap을 사용
  3) 모든 데이터를 처리한 이후 남은 k개에 대해서는 정렬을 한번 해줘야한다.
  ```
        stream : 8 9 1 7 5 6 2 10 3 5 8
        top k : 5
        heap
        8 9 1
        1 9 8
        1 9 8 7
        1 7 8 9
        1 7 8 9 5
        1 5 8 9 7 (income 6)
        6 5 8 9 7 (sd)
        5 6 8 9 7 (income 2 skip, income 10)
        10 6 8 9 7 (sd)
        6 10 8 9 7 (sd with smallest btw child)
        6 7 8 9 10 (skip 3,5, income 8)
        8 7 8 9 10 (sd)
        7 8 8 9 10 (done)
  ```

- sample code
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void swap(int* heap, int idx, int pidx)
{
    int tmp;
    tmp = heap[idx];
    heap[idx] = heap[pidx];
    heap[pidx] = tmp;
}

void push_heap(int* heap, int hsize, int* htop, int item)
{
    int cidx, pidx;
    int lcidx, rcidx;

    if( hsize > *htop ) {
        // construct min heap
        heap[*htop] = item;
        // go through parent links
        cidx = *htop;
        while( cidx != 0 ) {
            pidx = (cidx-1)/2; // parent
            if( heap[cidx] < heap[pidx] ) {
                swap(heap, cidx, pidx);
            }
            cidx = pidx;
        }
        *htop += 1;
    } else {
        // heap[0] < item
        // pop heap[0] and replace it with item
        heap[0] = item;
        // go through child links
        pidx = 0;
        while( pidx < hsize ) {
            lcidx = pidx*2 + 1;  // left child
            rcidx = pidx*2 + 2;  // right child
            if( lcidx >= hsize ) break;
            if( rcidx >= hsize ) { // no right child
                cidx = lcidx;
            } else {
                if( heap[lcidx] > heap[rcidx] ) cidx = rcidx;
                else cidx = lcidx;
            }
            if( heap[pidx] > heap[cidx] ) {
                swap(heap, pidx, cidx);
            }
            pidx = cidx;
        }
    }
}

int main(int argc, char** argv)
{
    //int stream[11] = {8, 9, 1, 7, 5, 6, 2, 10, 3, 5, 8}; // -> 7 8 8 9 10
    int stream[11] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}; // -> 7 8 11 9 10
    int topk = 5;
    int* heap;
    int hsize;
    int htop;
    int i;

    // create min heap
    hsize = topk; // heap size
    heap = (int*)malloc(hsize * sizeof(int));
    htop = 0;     // number of items in heap

    for( i = 0; i < 11; i++ ) {
        if( htop < hsize || heap[0] < stream[i] ) {
            push_heap(heap, hsize, &htop, stream[i]);
        }
    }

    for( i = 0; i < hsize; i++ ) {
        fprintf(stdout, "%d ", heap[i]);
    }
    fprintf(stdout, "\n");

    if( heap ) free(heap);
    return 0;
}
```

- bonus, priority queue
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char*   value;
    int     priority;
} element_t;

void swap(element_t** heap, int aidx, int bidx)
{
    element_t* tmp;
    tmp = heap[aidx];
    heap[aidx] = heap[bidx];
    heap[bidx] = tmp;
}

int push_heap(element_t** heap, int hsize, int* htop, element_t* element)
{
    int cidx, pidx;

    if( hsize > *htop ) {
        // construct max heap
        heap[*htop] = element;
        // go through parent links
        cidx = *htop;
        while( cidx != 0 ) {
            pidx = (cidx-1)/2; // parent
            if( heap[cidx]->priority > heap[pidx]->priority ) {
                swap(heap, cidx, pidx);
            }
            cidx = pidx;
        }
        *htop += 1;
        return 1;
    } else {
        return 0;
    }
}

element_t* pop_heap(element_t** heap, int hsize, int* htop)
{
    int cidx, pidx;
    int lcidx, rcidx;
    element_t* element;

    if( *htop == 0 ) return NULL;
    // pop heap[0]
    element = heap[0];
    // move last to root
    swap(heap, 0, *htop - 1);
    *htop -= 1;
    // construct max heap
    // go through child links
    pidx = 0;
    while( pidx < hsize ) {
        lcidx = pidx*2 + 1;  // left child
        rcidx = pidx*2 + 2;  // right child
        if( lcidx >= *htop ) break;
        if( rcidx >= *htop ) { // no right child
            cidx = lcidx;
        } else {
            if( heap[lcidx]->priority > heap[rcidx]->priority ) cidx = lcidx;
            else cidx = rcidx;
        }
        if( heap[cidx]->priority > heap[pidx]->priority ) {
            swap(heap, cidx, pidx);
        }
        pidx = cidx;
    }
    return element;
}

void print_heap(element_t** heap, int htop)
{
    int i;
    for( i = 0; i < htop; i++ ) {
        fprintf(stdout, "(%s, %d) ", heap[i]->value, heap[i]->priority);
    }
    fprintf(stdout, "\n");
}

int main(int argc, char** argv)
{
    element_t   stream[11] = {
        {"a", 8},
        {"b", 9},
        {"c", 1},
        {"d", 7},
        {"e", 5},
        {"f", 6},
        {"g", 2},
        {"h", 10},
        {"i", 3},
        {"j", 5},
        {"k", 8},
    };

    element_t** heap;
    int         hsize, htop;
    int         i;
    int         ret;
    element_t*  element;

    hsize = 8; // heap size
    heap = (element_t**)malloc( hsize * sizeof(element_t*));
    htop = 0;  // number of items in heap

    for( i = 0; i < 11; i++ ) {
        ret = push_heap(heap, hsize, &htop, &stream[i]);
        if( ret ) {
            fprintf(stdout, "[%d] (%s, %d) item pushed\n", i, stream[i].value, stream[i].priority);
            print_heap(heap, htop);
        } else {
            element = pop_heap(heap, hsize, &htop);
            fprintf(stdout, "[%d] (%s, %d) item popped\n", i, element->value, element->priority);
            print_heap(heap, htop);
            ret = push_heap(heap, hsize, &htop, &stream[i]);
            if( ret ) {
                fprintf(stdout, "[%d] (%s, %d) item pushed\n", i, stream[i].value, stream[i].priority);
                print_heap(heap, htop);
            }
        }
    }

    if( heap ) free(heap);
    return 0;
}

[0] (a, 8) item pushed
(a, 8)
[1] (b, 9) item pushed
(b, 9) (a, 8)
[2] (c, 1) item pushed
(b, 9) (a, 8) (c, 1)
[3] (d, 7) item pushed
(b, 9) (a, 8) (c, 1) (d, 7)
[4] (e, 5) item pushed
(b, 9) (a, 8) (c, 1) (d, 7) (e, 5)
[5] (f, 6) item pushed
(b, 9) (a, 8) (f, 6) (d, 7) (e, 5) (c, 1)
[6] (g, 2) item pushed
(b, 9) (a, 8) (f, 6) (d, 7) (e, 5) (c, 1) (g, 2)
[7] (h, 10) item pushed
(h, 10) (b, 9) (f, 6) (a, 8) (e, 5) (c, 1) (g, 2) (d, 7)
[8] (h, 10) item popped
(b, 9) (a, 8) (f, 6) (d, 7) (e, 5) (c, 1) (g, 2)
[8] (i, 3) item pushed
(b, 9) (a, 8) (f, 6) (d, 7) (e, 5) (c, 1) (g, 2) (i, 3)
[9] (b, 9) item popped
(a, 8) (d, 7) (f, 6) (i, 3) (e, 5) (c, 1) (g, 2)
[9] (j, 5) item pushed
(a, 8) (d, 7) (f, 6) (j, 5) (e, 5) (c, 1) (g, 2) (i, 3)
[10] (a, 8) item popped
(d, 7) (e, 5) (f, 6) (j, 5) (i, 3) (c, 1) (g, 2)
[10] (k, 8) item pushed
(k, 8) (d, 7) (f, 6) (e, 5) (i, 3) (c, 1) (g, 2) (j, 5)
```
    
### partial heap sort

- partial heap sort는 heap sort 알고리즘을 그대로 활용하면서 k건만 정렬되면 거기서 정지시키는 방식이다.  
- 결과물은 정렬되어 있다(ordered selection)  
- time complexity  

  > n + k*log(n)  

    : 처음 linear 시간에  heap을 구성 : n  
    : 그 다음부터는 shiftDown을 k번 수행하면 되기 때문에   
      전체 수행 시간이 n + k*log(n)  

### [quick select](http://en.wikipedia.org/wiki/Quickselect) 

- top-k selection 알고리즘은 quick select를 활용해서도 구현가능하다.  
- quick select  
  quick sort에서 사용되는 inner partion의 응용  
  k-th element를 선택하는 알고리즘이다.   
  
- time complexity

  > n  

- 이러한 quick select 알고리즘을 들여다 보면,  k-th elment를 선택하고 나면,  
  그것을 기준으로 오른쪽 배열이 바로 top-k list라는 것을 알 수 있을 것이다.    
  
- time complexity  

  > n + k*log(k)  

  결과물은 정렬되어 있지 않기(unordered selection) 때문에 정렬을 위해 추가적으로 k*log(k)만큼의 시간이 더 필요하다.
  quick select는 quick sort와는 다르게 storedIndex(pivot의 최종 위치)를 k와 비교하면서 한쪽 방향으로만 recursion을 수행하면 된다. 따라서, recursion 대신 while loop로 변경할 수 있다. 이러한 time complexity는 O(n)이다. stack tree를 그려서 연산이 수행되는 영역을 그려보면 quick sort의 연산과 어느정도 차이가 나는 지 알 수 있다. 수식으로는 [이 문서](https://stackoverflow.com/a/5945685/2289445)를 참고하면 이해하기 편하다.

- sample code
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void swap(int* list, int aidx, int bidx)
{
    int tmp;
    tmp = list[aidx];
    list[aidx] = list[bidx];
    list[bidx] = tmp;
}

int partition(int* list, int begin, int end, int pivot_index)
{
    int store_index;
    int pivot_value;
    int i;

    pivot_value = list[pivot_index];

    // move pivot value to the end
    swap(list, pivot_index, end);
    store_index = 0;
    for( i = begin; i < end; i++ ) {
        if( list[i] > pivot_value ) { // descending order
            swap(list, i, store_index);
            store_index += 1;
        }
    }
    // swap store_index and end(hold pivot)
    swap(list, store_index, end);
    // all value in list[0:store_index-1] are smaller than list[store_index]
    // that is, list[store_index] is 'store_index'-th largest value
    return store_index;
}

int main(int argc, char** argv)
{
    int list[11] = {8, 9, 1, 7, 5, 6, 2, 10, 3, 5, 8}; // -> store_index = 5, 8 9 7 8 10
    int topk = 5;
    int pivot_index;
    int store_index;
    int left, right;
    int i;

    left = 0;
    right = 10;
    pivot_index = (left + right)/2; // initial pivot

    store_index = partition(list, left, right, pivot_index);
    while( store_index != topk ) {
        if( store_index < topk ) {  // find right
            left = store_index+1;
            pivot_index = (left + right)/2;
        } else {                    // find left
            right = store_index-1;
            pivot_index = (left + right)/2;
        }
        store_index = partition(list, left, right, pivot_index);
    }

    fprintf(stdout, "store_index = %d\n", store_index);
    for( i = 0; i < store_index; i++ ) {
        fprintf(stdout, "%d ", list[i]);
    }
    fprintf(stdout, "\n");

    return 0;
}
``` 

### [merge sort](https://en.wikipedia.org/wiki/Merge_sort)

- 대용량 데이터를 정렬할때 유용하게 사용되는 알고리즘.  
  
- worst/average/best time complexity

  > n*log(n)  

- 3개의 list를 가지고 합치면서 정렬할 때, 유용하다. 예를 들면, 2/3/5로 나눠지는 n번째 정수를 구할 때
  - 1*2, 2*2, 3*2, 4*2, ...
  - 1*3, 2*3, 3*3, 4*3, ...
  - 1*5, 2*5, 3*5, 4*5, ...
  - 이 3개의 list를 merge sort로 정렬해서 하나의 list로 만들면서 n번째를 계산하는 방법을 예를 들 수 있다.
    - 단, 이미 입력 list들은 이미 정렬되어 있는 경우 효과적이다.

### [insertion sort](https://en.wikipedia.org/wiki/Insertion_sort)

- position을 이동하면서, 현재 item이 들어가야할 위치를 찾아서 집어 넣는 방식으로 정렬된다.
  
- worst/average time complexity

  > n^2

- best time complexity

  > n

    : 데이터가 이미 정렬된 경우에는 linear time, 따라서, ```이미 정렬된 list에 새로운 item을 추가할 때```, 매우 효과적이다.

### [selection sort](https://en.wikipedia.org/wiki/Selection_sort)
     
- list에서 최소값을 찾아서, 첫번째 포지션에 옮기고(swap) 그 다음 나머지 리스트에서 최소값을 찾아서 두번째 포지션에 옮기는 방식으로 정렬시킨다.
  
- worst/average/best time complexity
  
  > n^2

### [bubble sort](http://en.wikipedia.org/wiki/Bubble_sort)

- sorting을 배울때 가장 처음 배우는 알고리즘이다. 인접한 두 item을 비교해서 swap하는 방식으로 처리한다.
  
- worst/average/best time complexity 
 
  > n^2  

