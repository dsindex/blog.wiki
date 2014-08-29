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

* what is most probable hypothesis x given event y?
  - choose maximum a posteriori(map)
  - `argmax<sub>x'</sub>` p(x'|y), for all x'
  - 하얀공이 나왔을때 어떤 박스에서 나왔을 가능성이 가장 큰가?

```
     p(x) : prior, unknown distribution
               assume uniform,normal
               or sampling
                    p~(x) : approximated
               
                
     p(x|y) : posterior
                  update of p(x) given event y
                  
                  
     p(y|x) : likelihood
                  x is fixed
                  generation probability
                  emition probability
                  p(e1|h1)=10/40
                  p(e2|h1)=30/40
                  p(e1|h2)=20/40
                  p(e2|h2)=20/40
                 

     p(x|y) = p(y|x)p(x)/p(y)
     p(y) = sum p(y|x')p(x') for all x'
                 partition property
                 normalization factor
                 marginal likelihood
      예, 하얀공이 나올 확률은 : 
           p(e2|h1)×p(h1)=3/8=0.375
           박스#1을 선택하고 거기서 하얀공을
           뽑을 확률
           p(e2|h2)×p(h2)=1/4=0.25
           박스#2를 선택하고 거기서 하얀공을
           뽑을 확률
           따라서, 두 확률을 더하면된다. 0.625
           또한 하얀공이 뽑혔는데 그것이
           박스#1에서 나왔을 확률은 비율로
           계산하면 0.375/0.625=0.6

     sum p(x'|y) = 1 for all x'

동전던지기에 대한 inference와 maximum likelihood estimation
```