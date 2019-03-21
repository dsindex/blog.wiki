1. Word2Vec
  - [Efficient Estimation of Word Representations in
Vector Space](http://arxiv.org/pdf/1301.3781.pdf)
  - [Distributed Representations of Words and Phrases
and their Compositionality](http://arxiv.org/pdf/1310.4546.pdf)
  - [word2vec basic concept](https://towardsdatascience.com/word2vec-a-baby-step-in-deep-learning-but-a-giant-leap-towards-natural-language-processing-40fe4e8602ba)
  - [word2vec Parameter Learning Explained](https://arxiv.org/pdf/1411.2738.pdf)
  ![word2vec_1](https://raw.githubusercontent.com/dsindex/blog/master/images/word2vec_1.jpeg)
  ![word2vec_2](https://raw.githubusercontent.com/dsindex/blog/master/images/word2vec_2.jpeg)
  ![word2vec_3](https://raw.githubusercontent.com/dsindex/blog/master/images/word2vec_3.jpeg)
  ![word2vec_4](https://raw.githubusercontent.com/dsindex/blog/master/images/word2vec_4.jpeg)
  ![word2vec_5](https://raw.githubusercontent.com/dsindex/blog/master/images/word2vec_5.jpeg)
  - derivatives
  ```
  # softmax, loglikelihood에서 주로 사용되는 수식

  y = exp(x) / sum( exp(x') )

  log( y ) = log( exp(x) ) - log( sum( exp(x') ) )
           = x - log( sum( exp(x') ) ) 
           = -E

  # nagative sampling에서 주로 사용되는 수식

  sig(x) = 1 /  (1+exp(-x) ) 
         = 1 / ( 1 + ( 1/exp(x) ) ) 
         = 1 / ( exp(x) + 1 ) / exp(x) 
         = exp(x) / ( 1+exp(x) )

  1 - sig(x) = 1 - ( 1 / ( 1+exp(-x) ) ) 
             = ( ( 1 + exp(-x) ) - 1 ) / ( 1+exp(-x) )
             = exp(-x) / ( 1+exp(-x) ) 
             = ( 1 / exp(x) ) / ( 1 + ( 1/exp(x) ) )
             = ( 1 / exp(x) ) / ( exp(x) + 1 ) / exp(x) 
             = 1 / ( 1 + exp(x) )

  sig(x)' = exp(x) / ( exp(x) + 1 )^2
          = ( exp(x) / ( 1+exp(x) ) ) * ( 1 / ( 1+exp(x) ) )
          = sig(x) * ( 1 - sig(x) )


  log( sig(x) ) = log( 1 / (1+exp(-x) )

  이걸 미분하면, 

  ( 1 / sig(x) ) * sig'(x) = ( 1 / sig(x) ) * sig(x) * ( 1 - sig(x) ) 
                           = 1 - sig(x)

  즉, log( sig(x) )' = 1 - sig(x)


  log( sig(-x) ) 

  이걸 미분하면

  ( 1 / sig(-x) ) * sig'(-x) * (-1) 
     = ( 1 / sig(-x) ) * sig(-x) * ( 1 - sig(-x) ) * (-1) 
     = - 1 + sig(-x) 
     = -( 1 - ( 1 / ( 1+exp(x) ) ) ) 
     = -( ( 1+exp(x) ) - ( 1  / ( 1+exp(x) ) 
     = -( exp(x) / ( 1+exp(x) ) )
     = -sig(x)

  즉,  log( sig(-x) )' = -sig(x)


  E = -log( sig(x) ) - log( sig(-x) )

  이걸 미분하면

  E' = -( 1 - sig(x) ) + sig(x) = -1 + 2*sig(x)

  ( exp(x) - 1 ) / ( exp(x) + 1 ) 
      = exp(x) / ( exp(x) + 1 ) - ( 1 / ( exp(x) + 1 ) )
      = sig(x) - ( 1 - sig(x) ) = -1 + 2*sig(x)

  ```
  - [word2vec 관련 이론 정리](https://shuuki4.wordpress.com/2016/01/27/word2vec-%EA%B4%80%EB%A0%A8-%EC%9D%B4%EB%A1%A0-%EC%A0%95%EB%A6%AC/)
  - [Unifying Word Embeddings and Matrix Factorization — Part 1](https://medium.com/radix-ai-blog/unifying-word-embeddings-and-matrix-factorization-part-1-cb3984e95141)
  ![SGNS_1](/images/SGNS_1.png)
  ![SGNS_2](/images/SGNS_2.png)
  - [word2vec implementation using tensorflow](http://adventuresinmachinelearning.com/word2vec-tutorial-tensorflow/)
  - [hierarchical softmax](https://yinwenpeng.wordpress.com/2013/09/26/hierarchical-softmax-in-neural-network-language-model/)
  - [original google word2vec in C](https://code.google.com/p/word2vec/)
  - [gensim word2vec in python](http://radimrehurek.com/2013/09/deep-learning-with-word2vec-and-gensim/)
    - [optimization](http://radimrehurek.com/2013/09/word2vec-in-python-part-two-optimizing/)
    - [parallelizing](http://radimrehurek.com/2013/10/parallelizing-word2vec-in-python/)
  - [word2vec in tensorflow](https://www.tensorflow.org/versions/r0.7/tutorials/word2vec/index.html)
  - [word2vec in c++](https://github.com/jdeng/word2vec)
  - [word2vec in java](https://github.com/NLPchina/Word2VEC_java)
    - [parallelizing](https://github.com/siegfang/word2vec)
  - word2vec using nvidia GPU
    - [word2vec_cbow](https://github.com/fengChenHPC/word2vec_cbow)
      - [word2vec using nvidia GPU](http://corpocrat.com/2015/07/03/running-word2vec-in-nvidia-gpu/)    
    - [cuda-word2vec](https://github.com/whatupbiatch/cuda-word2vec)
  - [paragraph vector](http://cs.stanford.edu/~quocle/paragraph_vector.pdf)
    - [paragraph in c](https://github.com/zseymour/phrase2vec)
    - [doc2vec](http://radimrehurek.com/gensim/models/doc2vec.html)
    - [sentence2vec](https://github.com/klb3713/sentence2vec)

2. Gensim
  - how to install
    - install python2.7 (for example)
    ```
    wget --no-check-certificate http://www.python.org/ftp/python/2.7.3/Python-2.7.3.tar.bz2
    tar xf Python-2.7.3.tar.bz2
    cd Python-2.7.3
    ./configure --prefix=/usr/local
    make && make altinstall
    wget --no-check-certificate http://pypi.python.org/packages/2.7/s/setuptools/setuptools-0.6c11-py2.7.egg#md5=fe1f997bc722265116870bc7919059ea
    chmod +x setuptools-0.6c11-py2.7.egg
    ./setuptools-0.6c11-py2.7.egg --prefix=/usr/local
    wget --no-check-certificate https://pypi.python.org/packages/source/p/pip/pip-1.3.1.tar.gz
    tar xfz pip-1.3.1.tar.gz
    cd pip-1.3.1
    python2.7 setup.py install    
    ```
    - [install blas,atlas,lapack] (https://github.com/dsindex/blog/wiki/%5Btheano%5D--Deep-Learning,-Jumpto-with-Theano)
    - install numpy,scipy
    ```
    yum install numpy
    pip install numpy
    pip install scipy
    ```
    - [install gensim](http://radimrehurek.com/gensim/install.html)
      - [recent version included word2vec,doc2vec](https://github.com/piskvorky/gensim/)
    - install cython
    ```
    pip instal cython
    ```
  - test sources
    - [document_to_corpus.py](https://github.com/dsindex/blog/blob/master/document_to_corpus.py)
    - [transform.py](https://github.com/dsindex/blog/blob/master/transform.py)
    - [similarity.py](https://github.com/dsindex/blog/blob/master/similarity.py)
    - [dist_lsi.py](https://github.com/dsindex/blog/blob/master/dist_lsi.py)
    - [dist_lda.py](https://github.com/dsindex/blog/blob/master/dist_lda.py)
    - [build_word2vec.py](https://github.com/dsindex/blog/blob/master/build_word2vec.py)
    - [search_word2vec.py](https://github.com/dsindex/blog/blob/master/search_word2vec.py)
  - distributed word2vec
    - [word2vec in spark mllib](https://github.com/apache/spark/blob/master/examples/src/main/python/mllib/word2vec.py)

3. Related Topics
  - [from word2vec to doc2vec](http://eng.kifi.com/from-word2vec-to-doc2vec-an-approach-driven-by-chinese-restaurant-process/) 
  - [distributional semantics and word2vec](http://www.reddit.com/r/MachineLearning/comments/20my9s/from_word2vec_to_doc2vec_an_approach_driven_by/?utm_source=twitterfeed&utm_medium=twitter)
  - [From Word Embeddings To Document Distances](http://jmlr.org/proceedings/papers/v37/kusnerb15.pdf)
    - [WMD implementation](https://github.com/mkusner/wmd)
    - [FLANN](https://www.cs.ubc.ca/research/flann/uploads/FLANN/flann_manual-1.8.4.pdf)