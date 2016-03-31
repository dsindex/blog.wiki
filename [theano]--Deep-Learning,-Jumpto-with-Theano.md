
#### [installing Theano](http://deeplearning.net/software/theano/install_centos6.html#install-centos6)

* install blas, atlas, lapack
  - [repo file for redhat 6](https://github.com/dsindex/blog/wiki/%5Brepo%5D-epel.repo-for-redhat-6)

```
yum install blas-3.2.1-4.el6.x86_64  atlas-3.8.4-2.el6.x86_64 lapack-3.2.1-4.el6.x86_64  
yum install blas-devel-3.2.1-4.el6.x86_64.rpm atlas-devel-3.8.4-2.el6.x86_64.rpm lapack-devel-3.2.1-4.el6.x86_64.rpm

yum으로 안받아지는 경우 직접 설치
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
   










