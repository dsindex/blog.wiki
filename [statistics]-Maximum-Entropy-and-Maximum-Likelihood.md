예를 들어서,  학습데이터(sample)는 아래와 같이 구성되어 있다고 하자. 

| evidence X = { a,..,z }  | label Y = { 0, 1 } |
| ------          | ------:      |
| a               | 0            |
| b               | 1            |
| a               | 0            |
| c               | 0            |
| .....           | ....         |
| z               | 1            |

어떤 단어 a~z가 있고 그것들에 label 0 혹은 1이 붙어 있는 데이터. (단, 이 데이터에는 k, l, m에 대한 데이터는 없다) 이 학습데이터를 가지고 어떤 단어가 있을 때, 그것의 label이 0이 될지 1이 될지 결정하는 conditional probability model p(Y | X)를 구해보자. 

[`Bayesian Theorem`](http://en.wikipedia.org/wiki/Bayes'_theorem)으로부터 : 

> p(Y | X) = { p(X | Y) * p(Y) } / p(X)    

prior probability p(Y)는 학습데이터로부터 Y=0, Y=1 비율을 계산하면 얻을 수 있다.    
evidence p(X)는 상수이므로 :  

> p(Y | X) ~= p(X | Y) * p(Y)

```
P(Y=0 | X=a) ~= p(X=a | Y=0) * p(Y=0) = {(X=a 건수) / (Y=0 건수)} * (Y=0의 비율)
P(Y=1 | X=a) ~= p(X=a | Y=1) * p(Y=1) = {(X=a 건수) / (Y=1 건수)} * (Y=1의 비율)
....
P(Y=0 | X=z) ~= p(X=z | Y=0) * p(Y=0) = {(X=z 건수) / (Y=0 건수)} * (Y=0의 비율)
P(Y=1 | X=z) ~= p(X=z | Y=1) * p(Y=1) = {(X=z 건수) / (Y=1 건수)} * (Y=1의 비율)
```

그런데 이렇게 구한 확률이 모집단에도 그대로 적용될까?(타당한가?) 그렇다고 가정하고 구하는 방법이 바로 [`Maximum Likelihood Estimation`](http://en.wikipedia.org/wiki/Maximum_likelihood)이다. MLE 방법은 데이터로부터 역으로 모델 파라미터를 추정하는 기법으로 `데이터`와 `모델` 사이 `likelihood`를 최대화 시키는 방향으로 모델 파라미터를 결정한다.  

MLE에 대해서 좀더 자세하게 설명하면, 우선 likelihood를 알아야 한다. likelihood는 아래와 같이 정의된다. 

> L(theta|data) = p(data|theta)   
  
- theta : 모델 파라미터, p(X=x |Y=y), p(Y=y) 값들이라고 생각하면 된다. theta는 사실 random variable이 아니므로, p(data;theta)라고 표현하기도 한다. p(data|theta)는 관측데이터 자체의 확률로 language model과 비교하면 어떤 corpus 자체의 확률이라고 생각하면 된다. p(data|theta)는 data의 개별 sample에 대한 확률값의 곲으로 설명할 수 있는데, 위 예제의 샘플데이터로 표현하면 
  
```
log p(data|theta) = log { p(X=a,Y=0|theta) * p(X=b,Y=1|theta) * p(X=a,Y=0|theta) * p(X=c,Y=0|theta) .... }
              = log(p(X=a | Y=0)*p(Y=0)) + log(p(X=b | Y=1)*p(Y=1)) + log(p(X=c | Y=0)*p(Y=0)) ... ; theta
```           

theta는 'p(X=x |Y=y), p(Y=y)'가 가질 수 있는 수많은 combination 중 하나라고 할 수 있는데, 이중에 어떤 theta를 선택했을 때, p(data|theta) 값이 최대값을 가질까? 결국 샘플데이터에서 계산된 확률값을 사용할때 최대가 될것이다. 따라서, 이때의 likelihood를 maximum likelihood라고 한다.  

각설하고, 테이블로 구해진 p(Y | X)를 표현해보면 아래와 같다. 

|   | a   | b   | ... | k  | l  | m  | ... | z   |
|--- |---   |---   |---   |---  |---  |---  |---   | ---: |   
| 0 | 0.6 | 0.3 | ... |	?  | ?  | ?  | ... | 0.9 |
| 1 | 0.4 | 0.7 | ... |	?  | ?  | ?  | ... | 0.1 |

그런데, 여기서 k, l, m에 대한 확률값을 어떻게 결정할지가 문제다. 학습데이터에 나타나지 않은 정보인데 어떻게 할당할것인가? [`Principle of Maximum Entropy`](http://en.wikipedia.org/wiki/Principle_of_maximum_entropy)는 이 경우 conditional entropy H(Y | X)를 최대화시키는 p(Y | X)를 선택하는 방법을 사용한다. 즉, p(Y | X)가 uniform하다고 가정한다.    

예를 들어서 k, l, m에 대해서 아래와 같이 전부 Y=0일 확률이 1이라고 할당해 버리는 경우보다 

|   | a   | b   | ... | k  | l  | m  | ... | z   |
|--- |---   |---   |---   |---  |---  |---  |---   | ---: |   
| 0 | 0.6 | 0.3 | ... |	1.0  | 1.0  | 1.0  | ... | 0.9 |
| 1 | 0.4 | 0.7 | ... |	0.0  | 0.0  | 0.0  | ... | 0.1 |

잘 모르면 uniform 확률을 할당해서 H(Y | X)를 최대화 시키는 모델 p(Y | X)가 더 좋은 모델일 것이라는 말이다. evidence가 있는 데이터에 대해서는 H(Y | X)가 상수라고 하고, 'k, l, m'에 대해서만 H(Y | X)를 최대화시킨다.    

|   | a   | b   | ... | k  | l  | m  | ... | z   |
|--- |---   |---   |---   |---  |---  |---  |---   | ---: |   
| 0 | 0.6 | 0.3 | ... |	0.5  | 0.5  | 0.5  | ... | 0.9 |
| 1 | 0.4 | 0.7 | ... |	0.5  | 0.5  | 0.5  | ... | 0.1 |

학습데이터에 있는 경우에 대해서는 특별히 건드리지 않았는데, 이것을 보통 `consistent to training material`이라고 표현한다. 즉, 학습데이터를 매우 잘 표현하면서 동시에 H(Y | X)를 최대화 시키는 모델이 바로 가장 좋은 모델이라는 것이다. 이와 같은 기본 개념을 이해하고 나서, [이 문서](http://www.scai.fraunhofer.de/fileadmin/images/bio/data_mining/paper/crf_klinger_tomanek.pdf)에 나오는 Maximum Entropy Model의 수식 유도과정을 보면 좀더 이해하기 편할 것이다.    

 





 