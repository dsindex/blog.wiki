#### [deep learning survey](http://www.cs.unm.edu/~pdevineni/papers/Mo.pdf)

#### [tutorial](http://deeplearning.net/tutorial/deeplearning.pdf)

#### references
* [`Restricted Boltzman Machine`](http://en.wikipedia.org/wiki/Restricted_Boltzmann_machine)
  - [ref 1](http://abipictures.tistory.com/773)
  - [ref 2](http://imonad.com/rbm/restricted-boltzmann-machine/)

* [`Gibbs Sampling`](http://en.wikipedia.org/wiki/Gibbs_sampling)
  - [youtube 1](http://www.youtube.com/watch?v=QaojSzk7Hpw)
  - [youtube 2](http://www.youtube.com/watch?v=A8Jo6aQ8Lcg)

* `GPU` and [`CUDA`](http://ko.wikipedia.org/wiki/CUDA)
  - [using gpu](http://deeplearning.net/software/theano/tutorial/using_gpu.html)

* [`Theano`](http://deeplearning.net/software/theano/index.html)
  - [numpy](http://docs.scipy.org/doc/numpy/user/index.html)
  - [tutorial](http://deeplearning.net/software/theano/tutorial/index.html#tutorial)
  - 참고로 Theano의 한글발음은 [`테아노`](http://ko.wikipedia.org/wiki/%ED%85%8C%EC%95%84%EB%85%B8_(%EC%B2%A0%ED%95%99%EC%9E%90))이다.

* [Deep Learning,NLP,and Representations](http://colah.github.io/posts/2014-07-NLP-RNNs-Representations/)
  - Word Embeddings 

#### [installing Theano](http://deeplearning.net/software/theano/install_centos6.html#install-centos6)

* install blas, atlas, lapack
  - [repo file for redhat 6](https://github.com/dsindex/blog/wiki/%5Brepo%5D-epel.repo-for-redhat-6)

```
yum install blas-3.2.1-4.el6.x86_64  atlas-3.8.4-2.el6.x86_64 lapack-3.2.1-4.el6.x86_64  

yum으로 안받아지는 경우 직접 설치 : blas-devel, atlas-devel, lapack-devel
 
atlas-devel-3.8.4-2.el6.x86_64.rpm  
blas-devel-3.2.1-4.el6.x86_64.rpm 
lapack-devel-3.2.1-4.el6.x86_64.rpm
```

* install nose

```
pip install nose
```

* [import theano  오류](http://stackoverflow.com/questions/21342931/error-importing-theano)

```
python2.7을 altinstall로 설치할 경우 
./configure --prefix=/usr/local --enable-shared
이렇게 해야 하는데, /usr/local/lib 경로가 /etc/ld.so.conf에 없기 때문에 
문제가 된다.  따라서, 추가하고 ldconfig를 실행.
```
   










