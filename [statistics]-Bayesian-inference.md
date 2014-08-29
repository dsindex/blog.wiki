[Bayesian inference 1](http://en.wikipedia.org/wiki/Bayesian_inference)  
[Bayesian inference 2](https://www.dropbox.com/s/2cpn86bjj9caaxc/ML_Class2.pdf?dl=0)

* unknown variable x
  - hidden variable, hypothesis, state, model, parameter
  - hypothesis example
``` 
h1 : 박스#1(빨간공 10, 하얀공 30)
h2 : 박스#2(빨간공 20, 하얀공 20)
```
 
* data y
  - observation variable, signal, event
  - event example
```
e1 : 빨간공
e2 : 하얀공
```   
    
* generation process
  - x --> y
  - example
```
h1 -> e1
h1 -> e2
h2 -> e1
h2 -> e2
```

* what is the most probable hypothesis x given event y?
  - choose maximum a posteriori(map)
  - argmax<sub>x'</sub> p(x' | y), for all x'
  - example
```
하얀공(e1)이 나왔을때 어떤 박스(h)에서 나왔을 가능성이 가장 큰가?
argmax { p(h1 | e1), p(h2 | e1) }
```

* p(x)
  - prior, unknown distribution
  - assume uniform/normal/etc distribution
  - sampling and approximate p~(x)
  - example
```
p(h1) = 0.5
p(h2) = 0.5
```
               
* p(x|y)
  - posterior
  - update belief of p(x) given event y
  - example
```
p(h1 | e1)
p(h1 | e2)
```
                  
* p(y|x)
  - likelihood
  - x is fixed
  - generation probability, emission probability
  - example
```
p(e1 | h1) = 10/40
p(e2 | h1) = 30/40
p(e1 | h2) = 20/40
p(e2 | h2) = 20/40
```                 
  
* p(y)
  - sum p(y | x')p(x') for all x'
  - partition property
  - normalization factor
  - marginal likelihood
  - example
```
예, 하얀공이 나올 확률은 = 박스#1을 선택하고 거기서 하얀공을 뽑을 확률 + 박스#2를 선택하고 거기서 하얀공을 뽑을 확률
p(e2 | h1) * p(h1) = 3/8 = 0.375
p(e2 | h2) * p(h2) = 1/4 = 0.25
           
따라서, 두 확률을 더하면 : 0.625
```

* p(x | y)
  - p(x, y)/p(y) = {p(y | x)p(x)}/p(y) = {p(y | x)/p(y)} * p(x)
  - event y가 발생한 이후 p(x)는 '{p(y | x)/p(y)}'만큼 업데이트된다. 즉, `likelihood`를 `marginal likelihood`로 나눈 비율만큼 업데이트된다.
  - sum p(x' | y) = 1 for all x'
  - example
```           
하얀공(e2)이 뽑혔는데 그것이 박스#1(h1)에서 나왔을 확률 : 

p(h1 | e2) = { p(e2 | h1) * p(h1) } / { p(e2 | h1) * p(h1) + p(e2 | h2) * p(h2) }
           = 0.375/0.625=0.6
p(h2 | e2) = 0.4

즉, p(h1)은 최초 '0.5'였지만, event e2(혹은 evidence)가 발생한 이후 p(h1 | e2)값이 '0.6'이 되면서 
hypothesis h1이 좀더 적합한 가설(혹은 model)이 된다. 
```

* 동전 던지기에 대한 inference & model fitting(learning)
  - 위에서 사용된 example에서 박스#1, 박스#2를 각각 아래와 같이 치환해보자. 
    - M : m1 : 앞면이 나올 확률 p = 1/4, m2 : 앞면이 나올 확률 p = 1/2
    - E : 빨간공 -> head, 하얀공 -> tail
  - 그러면, 동전의 앞면이 나올 확률 p에 대한 inferene는 동일한 과정으로 설명될 수 있다. 
  - 최초 p(m1) = p(m2) = 1/2
  - E = 'tail'
  - p(m1 | 'tail') = 0.6, 따라서, m1이 좀더 적합하다. 
  - E = 'tail'->'tail'->'head'
    - 이런 경우는 p(m1 | 'tail,tail,head')를 계산해야하는데
    - likelihood p('tail,tail,head' | m1) = p('tail' | m1) * p('tail' | m1) * p('head' | m1)
    - marginal likelihood P(E)는 모든 가능한 m이 m1,m2만 있는 경우라면 상관없겠지만, 무한대로 존재가능한 경우 계산이 불가능하다.
    - p(m1 | 'tail,tail,head'), p(m2 | 'tail,tail,head')의 대소관계 비교에서는 p(E)는 생략가능
  - observation이 늘어날수록 model에 대한 선호도는 분명해짐
  - 어느정도 데이터를 더 관찰해서 model의 확률을 통해 선호되는 model을 선택했다면, 이번에는 다른 model과 비교해본다. 
    - 예를 들어, m1은 그대로 두고 'm2 : 앞면이 나올 확률 p = 1/5'로 변경
    - 이렇게 한 상태에서 동일한 과정을 수행하면 m1보다 m2가 더 적합한 model일수 있다. 
    - 다시 선택된 model을 그대로 두고, 다른 model을 수정하고 같은 과정을 반복
    - 유의미한 차이가 없을때까지 이 과정을 반복하면 최종 model이 선택될 것이다. 
  - `maximum likelihood`를 이용해서 적합한 model을 선택하는 방법과 비교해보자. [참고](https://github.com/dsindex/blog/wiki/%5Bstatistics%5DMaximum-Likelihood-and-Maximum-Entropy) 