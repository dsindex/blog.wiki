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

* what is most probable hypothesis x given event y?
  - choose maximum a posteriori(map)
  - argmax<sub>x'</sub> p(x'|y), for all x'
  - example
```
하얀공(e1)이 나왔을때 어떤 박스(h)에서 나왔을 가능성이 가장 큰가?
argmax { p(h1 | e1), p(h2 | e1)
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
  - update of p(x) given event y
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
p(e1|h1)=10/40
p(e2|h1)=30/40
p(e1|h2)=20/40
p(e2|h2)=20/40
```                 

* p(x|y)
  - p(y|x)p(x)/p(y)
  
* p(y)
  - sum p(y|x')p(x') for all x'
  - partition property
  - normalization factor
  - marginal likelihood
  - example
```
예, 하얀공이 나올 확률은 = 박스#1을 선택하고 거기서 하얀공을 뽑을 확률 + 박스#2를 선택하고 거기서 하얀공을 뽑을 확률
p(e2|h1)×p(h1)=3/8=0.375
p(e2|h2)×p(h2)=1/4=0.25
           
따라서, 두 확률을 더하면 : 0.625
           
또한 하얀공이 뽑혔는데 그것이 박스#1에서 나왔을 확률은 비율로 계산하면 : 0.375/0.625=0.6
```

     sum p(x'|y) = 1 for all x'

동전던지기에 대한 inference와 maximum likelihood estimation
```