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
  - argmax<sub>x'</sub> p(x' | y), for all x'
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
p(e1 | h1) = 10/40
p(e2 | h1) = 30/40
p(e1 | h2) = 20/40
p(e2 | h2) = 20/40
```                 
  
* p(y)
  - sum p(y|x')p(x') for all x'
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

* 동전 던지기에 대한 inference
