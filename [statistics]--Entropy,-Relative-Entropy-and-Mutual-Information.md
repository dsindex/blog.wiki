[Elements of Information Theory (Thomas M. Cover, Joy A. Thomas)](https://web.cse.msu.edu/~cse842/Papers/CoverThomas-Ch2.pdf)
 
Chapter 2. Entropy, Relative Entropy and Mutual Information

#### Entropy
 
> Entropy is Measure of uncertainty of a random variable
 
![entropy_1](https://dl.dropboxusercontent.com/u/5061852/entropy_1.jpg)

* 위와 같이 정의한다면, H(X)의 단위는 bit이고  H(X)는 log(1/p(X))의 exectation이라고 할 수 있다. 또한, H(X) 는 항상 0보다 크거나 같다. X = { 0, 1 } 이고 p(X=0) = p 인 경우, X의 엔트로피 H(X) 혹은 H(p)는 아래 그래프와 같다. p=0 or 1 인 경우 엔트로피는 최소값이며, p=1/2인 경우 최대값이다. 엔트로피는 달리 "the minimum expected number of binary question"으로도 해석될 수 있다.

![entropy_2](https://dl.dropboxusercontent.com/u/5061852/entropy_2.jpg)