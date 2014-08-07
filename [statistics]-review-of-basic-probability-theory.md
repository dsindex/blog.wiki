statistics 관련된 논문이나 자료를 볼때, 항상 terminology가 이해가 안되거나 헷갈리는 부분이 있는데 여기서는 이것들을 어느정도 정리하고 가자. `definition`에 대해 알아보려면 이것([`Linguist's Guide to Statistics`](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.48.3847))을 추천한다.  

* sample space
  - set of elementary outcomes
  - 예, 주사위 던지기 시행에서라면 {1,2,...,6}
* event
  - subset of sample space
  - 예, empty, {1},{6},{1,5},{1,4,5},....,{1,2,3,4,5,6}
* probability measures(or simply probability)
  - a probability measure is a function from events
    f : event -> [0,1]
* conditional probability and Bayesian inversion
  - P(A | B) = P(A,B)/P(B) = {P(B | A)*P(A)} / P(B)
  - P(A) : prior probability, 아무 조건이 없는 상태에서의 확률
  - P(A | B) : posterior probability, updated probability of A knowing B, 다른 사건이 벌어진 상태에서의 확률
* partition
  - A(i)<sub>i=1,2,...,N</sub>가 sample space에서의 event라고 하자., A(i) != A(j)이고 'sum(P(A(i)))<sub>i=1,2,...,N</sub> = 1'을 만족할 경우, A(i)<sub>i=1,2,...,N</sub>를 sample space의 partition이라고 한다. 
  - partition은 여러 응용에서 사용되는 개념인데, 대표적인 것은 아래와 같다. 
    ![partition](https://dl.dropboxusercontent.com/u/5061852/partition.png)   
* random variable(stochastic variable)
  - function from sample space to real numbers  
    f : elementary event -> R
  - 직관적으로 생각하면 sample space를 어떤 실수로 매핑시켜둔것인데, 예를 들면 주사위던지기에서     
    f : {one,two,three,four,five,six} -> {1,2,3,4,5,6}
* discrete and continuous random variable
  - discrete : random variable is finite or countable
    - 예) X = {1,2,3,4,5,6}
  - continuous : random variable is continuous and differentiable except a finite number of points
    - 예) X = [-infinite,+infinite]
 

