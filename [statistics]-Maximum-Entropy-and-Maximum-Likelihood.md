예를 들어서,  학습데이터(sample or observation)는 아래와 같이 구성되어 있다고 하자. 

| X = { a,..,z }  | label Y = { 0, 1 } |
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

p(X)는 상수이므로 : 

> p(Y | X) ~= p(X | Y) * p(Y)

따라서, 우리는 'p(X=_x_ |Y=_y_), p(Y=_y_)' 값들을 알아야 p(Y | X) 모델을 완성할 수 있다. 이를 구하기 위해서 [`Maximum Likelihood Estimation`](http://en.wikipedia.org/wiki/Maximum_likelihood) 방법을 사용해보자. MLE는 데이터로부터 역으로 모델 파라미터를 추정하는 기법으로 `데이터`와 `모델` 사이 `likelihood`를 최대화 시키는 방향으로 모델 파라미터를 결정한다. (_**find the parameter values that make the observed data most likely**_) 

MLE를 이해하려면, 우선 likelihood를 알아야 한다. likelihood는 아래와 같이 정의된다. 

> L(theta|data) = p(data|theta)   
  
- theta : 모델 파라미터, p(X=_x_ |Y=_y_), p(Y=_y_) 값들이라고 생각하면 된다. theta는 사실 random variable이 아니므로, p(data;theta)라고 표현하기도 한다. p(data|theta)는 관측데이터 자체의 확률로 language model과 비교하면 어떤 corpus 자체의 확률이라고 생각하면 된다. p(data|theta)는 data의 개별 sample에 대한 확률값의 곲으로 설명할 수 있는데, 위 예제의 샘플데이터로 표현하면(보통은 log를 취한다) :
  
```
log p(data|theta) = log { p(X=a,Y=0|theta) * p(X=b,Y=1|theta) * p(X=a,Y=0|theta) * p(X=c,Y=0|theta) .... }
              = log(p(X=a | Y=0)*p(Y=0)) + log(p(X=b | Y=1)*p(Y=1)) + log(p(X=c | Y=0)*p(Y=0)) ... ; theta
```

theta는 'p(X=_x_ | Y=_y_), p(Y=_y_)'가 가질 수 있는 수많은 combination 중 하나라고 할 수 있는데, 이중에 어떤 theta를 선택했을 때, p(data|theta) 값이 최대값을 가질까? 최대값을 선택하는 방법은 기본적으로 `편미분`이다. 예를 들어, 'p(X=a | Y=0)=A,p(X=a | Y=0)=1-A'에 대해 계산하고 싶은 경우 log p(data|theta)를 해당 파라미터로 편미분한다. 

```
(a,0),(a,0),(a,1) 샘플만 있다고 가정한 경우 : 

d[log p(data|theta)]/d[A] = 1/(A*p(Y=0)) + 1/(A*p(Y=0)) + 1/((1-A)*p(Y=1)) = 0
p(Y=0) + p(Y=1) = 1

최대값을 찾기 위해서 우변을 0으로 두고 정리하면

B = p(Y=0)
1/(A*B) + 1/(A*B) + 1/((1-A)*(1-B)) = 0

```  

모든 파라미터에 대해서 비슷한 방식으로 위 수식을 만족하는 값을 찾으면 되는데, 이때의 likelihood를 maximum likelihood라고 한다.

* 참고할만한 문서
  - [이 문서](http://statgen.iop.kcl.ac.uk/bgim/mle/sslike_3.html)는 MLE에 대한 기본 컨셉을 잘 설명하고 있다.
  - [이 문서](http://www.ysbl.york.ac.uk/~garib/mres_course/2010/Lecture4.pdf)는 normal distribution에서 MLE로 평균과 분산을 추정하는 방법에 대해 설명하고 있다.
  - [이 문서](http://www.cs.princeton.edu/courses/archive/spr08/cos511/scribe_notes/0414.pdf)는 MLE와 Maximum Entropy 방법을 사용해서 conditional probability density를 추정하는 방법에 대해서 설명하고 있다.  

* probability와 likelihood의 차이점
  - probability : knowing parameters -> prediction of outcomes
  - likelihood  : observation of data -> estimation of parameters   

각설하고, p(Y | X)가 아래와 같다고 하자. 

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

잘 모르면 uniform 확률을 할당해서 H(Y | X)를 최대화 시키는 모델 p(Y | X)가 더 좋은 모델일 것이라는 말이다. 관측된(observed) 데이터에 대해서는 H(Y | X)가 상수라고 하고, 'k, l, m'에 대해서만 H(Y | X)를 최대화시킨다.    

|   | a   | b   | ... | k  | l  | m  | ... | z   |
|--- |---   |---   |---   |---  |---  |---  |---   | ---: |   
| 0 | 0.6 | 0.3 | ... |	0.5  | 0.5  | 0.5  | ... | 0.9 |
| 1 | 0.4 | 0.7 | ... |	0.5  | 0.5  | 0.5  | ... | 0.1 |

학습데이터에 있는 경우에 대해서는 특별히 건드리지 않았는데, 이것을 보통 `consistent to training material`이라고 표현한다. 즉, 학습데이터를 매우 잘 표현하면서 동시에 H(Y | X)를 최대화 시키는 모델이 바로 가장 좋은 모델이라는 것이다. 이와 같은 기본 개념을 이해하고 나서, [이 문서](http://www.scai.fraunhofer.de/fileadmin/images/bio/data_mining/paper/crf_klinger_tomanek.pdf)에 나오는 Maximum Entropy Model의 수식 유도과정을 보면 좀더 이해하기 편할 것이다.    

 





 