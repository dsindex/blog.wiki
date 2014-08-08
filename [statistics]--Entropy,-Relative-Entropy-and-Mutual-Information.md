[Elements of Information Theory (Thomas M. Cover, Joy A. Thomas)](https://web.cse.msu.edu/~cse842/Papers/CoverThomas-Ch2.pdf)
 
Chapter 2. Entropy, Relative Entropy and Mutual Information

#### Entropy
 
> Entropy is Measure of uncertainty of a random variable
 
![entropy_1](https://dl.dropboxusercontent.com/u/5061852/entropy_1.jpg)

* 위와 같이 정의한다면, H(X)의 단위는 bit이고  H(X)는 log(1/p(X))의 exectation이라고 할 수 있다. 또한, H(X) 는 항상 0보다 크거나 같다. X = { 0, 1 } 이고 p(X=0) = p 인 경우, X의 엔트로피 H(X) 혹은 H(p)는 아래 그래프와 같다. p=0 or 1 인 경우 엔트로피는 최소값이며, p=1/2인 경우 최대값이다. 엔트로피는 달리 "the minimum expected number of binary question"으로도 해석될 수 있다.

![entropy_2](https://dl.dropboxusercontent.com/u/5061852/entropy_2.jpg)

#### Joint Entropy and Conditional Entropy
 
* discrete random variable X, Y에 대한 joint entropy는 아래와 같이 정의된다.  
  ![entropy_3](https://dl.dropboxusercontent.com/u/5061852/entropy_3.jpg)

* conditional entropy는 아래와 같이 정의된다.  
  ![entropy_4](https://dl.dropboxusercontent.com/u/5061852/entropy_4.jpg)

* conditional entropy H(Y|X)는 maximum entropy model에서 사용되는 아주 중요되는 수식. joint probability와 마찬가지로 joint entropy에도 chain rule이 적용되는데, 그것은 아래와 같다.  
  ![entropy_5](https://dl.dropboxusercontent.com/u/5061852/entropy_5.jpg)
  - 'H(X, Y) = H(X) + H(Y|X)' 이 chain rule은 'p(X, Y) = p(X) * p(Y|X)' 이 수식의 양변에 log를 취했을 때, 'log p(X,Y) = log p(X) + log p(Y|X)' 이와 같이 변형되는 성질을 이용해서 증명되기 때문에, joint probability chain rule의 연장선 상에 존재한다고 할 수 있다.
  - 만약, 어떤 random variable Z가 condition으로 주어진다면 H(X,Y)는 어떻게 될까?
    - H(X,Y | Z) = H(X|Z) + H(Y|X,Z)

#### Relative Entropy And Mutual Information
 
어떤 (실제)확률 분포 p(X)와  어떤 (추정된)확률 분포 q(X)와의 거리는 어떻게 계산할 수 있을까?
 
아래와 같이 정의된 Relative Entropy(혹은 KL-distance)를 사용하면 된다.