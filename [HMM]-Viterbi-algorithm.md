### [Hidden Markov Model](http://blog.daum.net/hazzling/15669927) 
### 히든 마코브 모델에서 비터비 디코딩을 구현하는 방법에 대한 스케치. 
  - [참고](http://wiki.devsearch.co.kr/index.php?title=비터비_알고리즘)
  - ![viterbi algorithm](https://dl.dropboxusercontent.com/u/5061852/viterbi.png)
```
1. 시간 t ( 1 ~ T )에서 각 상태 j ( 1 ~ N )별로  
    - delta t ( j ) 값 : 1개
    - delta 값은 최대값이므로 그러한 조건을 만족하는 이전 상태는 psi t ( j ) :  1개

2.  마지막 time T에서  delta T ( 1 ), delta T ( 2 ), ... , delta T ( N ) 중에서 최대값인 상태가 우리가 구하고자 하는 상태열(state sequence)의 마지막 상태

3. 이 상태를 q* ( T ) 라고 하자

4. q* ( T ) 상태에서 대응하는 이전 상태는 psi T ( q* ( T ) ) 에 저장되어 있다

5. back-tracking을 하면서 t=1 까지 돌아가면 해당 path가 최적의 해

6. 만약,  n-best 개의 path를 찾으려면 어떻게 해야할까? 
    - 각 상태에서 delta, psi 를 n개씩 유지한다 
    - q* ( T ) 값도 역시 n개를 구한다
    - back-tracking을 n개에 대해서 적용하면 될까?
    - 나이브한 방법 : http://stackoverflow.com/questions/13768335/finding-the-top-k-viterbi-paths-in-hmm  
    - 아래 논문을 읽어보자  
      "The k-best paths in Hidden Markov Models. Algorithms and Applications to Transmembrane Protein Topology Recognition"
       http://uwspace.uwaterloo.ca/bitstream/10012/4603/1/thesis.pdf
    - 실용적으로 사용할만한 구현을 하려면 좀더 효율적인 다른 방법을 사용해야한다 
    - k-best Viterbi A* 알고리즘에 대해 공부해봐야겠다. 
``` 

