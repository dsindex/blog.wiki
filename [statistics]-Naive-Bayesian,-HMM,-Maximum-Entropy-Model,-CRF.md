[Classical Probabilistic Models and Conditional Random Fields](http://www.scai.fraunhofer.de/fileadmin/images/bio/data_mining/paper/crf_klinger_tomanek.pdf)

![cmp_1](https://dl.dropboxusercontent.com/u/5061852/cmp_1.png)

자료를 읽어보면, 네가지 모델의 차이점을 명확히 알 수 있을 것이다. 

#### Naive Bayes

![cmp_2](https://dl.dropboxusercontent.com/u/5061852/cmp_2.png)

기본적으로 결합확률은 아래와 같이 풀어쓸수 있다. 

```
p(y, X) = p(y) * p( X | y) = p(y) * product { p(x(i) | x(i-1), x(i-2), ..., x(1), y) }  where i = 2 ~ m
( X는 확률변수 x들의  vector로 쓰자)
```

product { . } 부분을 계산하는 것은 매우 힘들기 때문에, `Naive Bayesian`에서는 모든 확률변수 x들은 서로 독립적이라고 가정한다. 그러면, p(y, x)는 위 (4) 수식과 같이 단순해진다. 이러한 단순화(independency assumption)은 real world를 완전히 모델링하지는 못하지만  approximation이므로 여러 응용에서 사용되고 있다. 

스팸 문서와 햄 문서를 Naive Bayesian으로 구분하려고 하는 경우,  확률변수 x에 해당하는 것은 단어 그 자체이며(x = { 0, 1 }) x들 사이는 독립적이라고 가정했으므로, x(i)와 x(j) 사이의 dependency를 잡아내기는 힘들다. y는 single variable이며 p(y, X)를 이용해서 p(y | X)를 계산하므로 

> predict single class by using joint probability

Naive Bayesian 모델의 learning은 결국 class 확률 p(y)과 feature 확률 p(x(i) | y)을 학습데이터로부터 계산하는 것인데, `Maximum Likelihood Estimation` 방법을 사용하게 된다. Inference는 주어진 feature vector X에 대해서 p(y, X)를 계산해서 가장 큰 p(y, X)에 해당하는 y의 값을 해당하는 class로 결정하게 된다.  

#### Hidden Markov Model

![cmp_3](https://dl.dropboxusercontent.com/u/5061852/cmp_3.png)

Naive Bayesian에서는 한개의 output variable y에 대해서만 고려했는데,  y가 한개가 아닌 sequence Y가 될 경우를 생각해보자. (Y는 확률변수 y들의 vector로 쓰자) 이런 경우는 Naive Bayesian production으로 p(X, Y)를 계산할 수 있을 것이다. 

```
p(X, Y) = product { p(y(i) * p(x(i) | y(i))) } where i = 1 ~ n
```

즉, 각각의 포지션 i에 해당하는 observation x(i)는 오직 y(i)로부터만 생성된다. 그런데, 이러한 가정은 Naive Bayesian의 무리한 가정을 그대로 사용하는 것이므로 좀더 그럴듯한 가정인 'y(i)는 y(i+1)과 dependency가 있다'를 추가해 볼 수 있을 것이다. 이것이 바로 잘 알려진 수식 (7)번, HMM 모델이다. 

HMM은 Naive Bayesian의 확장이므로 결국 

> predict sequence of class by using joint probability

또한, HMM도 Naive Bayesian의 단점(independency assumption)을 그대로 가지고 있다고 봐도 된다. HMM의 learning과 inference는 [이 문서](http://blog.daum.net/hazzling/17187116)를 보면 된다.

 