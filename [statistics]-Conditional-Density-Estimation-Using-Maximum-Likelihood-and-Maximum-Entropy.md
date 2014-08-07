[Conditional Density Estimation](http://www.cs.princeton.edu/courses/archive/spr08/cos511/scribe_notes/0414.pdf)

model parameter estimation에서 아주 중요한 컨셉에 대해 설명한 자료라고 생각되어서 번역을 해볼까한다.(~~잘될지 모르겠지만~~)

번역을 하기 전에, 우선 probability theory의 기본적인 용어(terminology)에 대해 알아보도록 하자. 읽어볼 자료 : [basic probability theory](https://github.com/dsindex/blog/wiki/%5Bstatistics%5D-review-of-basic-probability-theory)
 
----
사전지식
----



----
번역
----
Summary. 이번 강의에서는 random sample(관측데이터)로부터 `probability density function(pdf)`을 추정하는 방법 대해 알아보기로 하자. 이러한 추정은 `probability modeling` 혹은 `density estimation`이라고도 하는데, 두가지 표준적인 방법인 `maximum likelihood`와 `maximum entropy`에 대해 소개한다. 

1. Conditional Density Estimation

