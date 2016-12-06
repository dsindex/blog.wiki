- [Hidden Markov Model](http://blog.daum.net/hazzling/15669927) 
- 히든 마코브 모델에서 비터비 디코딩을 구현하는 방법에 대한 스케치. 
![viterbi algorithm](https://dl.dropboxusercontent.com/u/5061852/viterbi.png)
```
1. 시간 t ( 1 ~ T )에서 각 상태 j ( 1 ~ N )별로  
    - delta t ( j ) 값 : 1개
    - delta 값은 최대값이므로 그러한 조건을 만족하는 이전 상태는 psi t ( j ) :  1개

2.  마지막 time T에서  delta T ( 1 ), delta T ( 2 ), ... , delta T ( N ) 중에서 최대값인 상태가 우리가 구하고자 하는 상태열(state sequence)의 마지막 상태

3. 이 상태를 q* ( T ) 라고 하자

4. q* ( T ) 상태에서 대응하는 이전 상태는 psi T ( q* ( T ) ) 에 저장되어 있다

5. back-tracking을 하면서 t=1 까지 돌아가면 해당 path가 최적의 해

6. 만약,  n-best 개의 path를 찾으려면 어떻게 해야할까? 
  - 아래 내용을 참조하자.
```
- n-best path 등에 대한 간략한 정리
```
http://www.cs.rochester.edu/u/james/CSC248/Lec9.pdf

1. viterbi와 beam search 차이점
    - viterbi는 optimal search
    - beam search는 approximation
    - 모든 timestep에서 back pointer의 수는 동일
    - beam size가 state의 수와 같다면 viterbi와 동일
    - beam과 n-best는 아무 관련이 없다.
    - beam은 긴 sequence에서도 빠른 처리속도를
       얻는데 적합한 방식이다.

2. lattice는 sync, async 구조가 있음
    - time step마다 state가 존재하는 sync
    - path의 길이가 다를 수도 있는 async
       : timestep을 정의하기 애매하다
    - beam search는 sync 구조에서 사용가능
      : 같은 timestep에서 sorting을 해야하기 때문

3. lattice의 모양은 async인 경우가 많다
    - 예) abcde -> ab/cde, ab/c/de
    - 전이확률, 생성확률을 누적하면 path의 길이가
       짧은 쪽이 유리하게 되는데 이런 문제는 
       best-first search와 a* search 차이점을 보면
       힌트를 얻을 수 있지 않을까?
    - best-first search는 agenda라고 하는 ordered queue를
      사용하는데, 기본적으로 1-best viterbi와 같다
      다음 timestep으로 확장시 길이가 짧은 path가
      더 유리한 문제가 있으므로 a* search를 이용해서
      보정 가능하다.

4. n-best viterbi
    - 모든 state에 (back pointer, prob)을 하나씩
      유지하는 것이 1-best viterbi인데
    - 이를 n개로 늘리고 
    - 각 timestep에서 (state의 수) x n 번 확률을 계산해서
      상위 n개를 선택한다.
      그러면 back pointer는 n개만큼 생긴다.
    - 마지막 timestep에서 정렬하고 n개에 대해
       backtracking을 하면 n-best path를 구성
    - sync, async lattice에 무관하게 처리 가능하다.
    - n-best viterbi beam search라는 것도 있다
       : 단순히 beam 컨셉을 적용하면 되는데
         async lattice에서는 사용하기 곤란하다

5. multipath search
    - lattice에서 러프한 방식으로 n-best path를 찾는다
    - 그 다음 좀더 정교한 knowledge를 이용해서
       path들을 정렬한다
    - two-path search라고도 부른다.
    - 전이확률, 생성확률 등의 계산이 곤란한 경우
      뭔가 다른 방식으로 처리할때 필요해보인다
```
