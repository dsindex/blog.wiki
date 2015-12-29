1. Andrew Ng's lecture notes
  - [Supervised Learning](http://cs229.stanford.edu/notes/cs229-notes1.pdf)
  - [Generative Learning Algorithms](http://cs229.stanford.edu/notes/cs229-notes2.pdf)
  - [Support Vector Machines](http://cs229.stanford.edu/notes/cs229-notes3.pdf)
  - [Learning Theory](http://cs229.stanford.edu/notes/cs229-notes4.pdf)
  - [Regularization and Model Selection](http://cs229.stanford.edu/notes/cs229-notes5.pdf)
  - [The perceptron and large margin classifiers](http://cs229.stanford.edu/notes/cs229-notes6.pdf)

2. Review
  - [Multilayer Perceptron - dtreg.com](http://www.dtreg.com/mlfn.htm)
  - [Multilayer Perceptron - deeplearning.net](http://deeplearning.net/tutorial/mlp.html)
  - [Gradient Descent and Linear Regression](http://spin.atomicobject.com/2014/06/24/gradient-descent-linear-regression/)
  - [Gradient Descent vs Stochastic Gradient Descent](http://www.quora.com/Whats-the-difference-between-gradient-descent-and-stochastic-gradient-descent)
  - [Word Embedding](http://colah.github.io/posts/2014-07-NLP-RNNs-Representations/)
  - [A Neural Probabilistic Language Model](http://jmlr.org/papers/volume3/bengio03a/bengio03a.pdf)
    - [NPML toolkit](http://nlg.isi.edu/software/nplm/)
      - [git](https://github.com/kpu/nplm)
  - [NEURAL NETWORK BASED LANGUAGE MODELS FOR HIGHLY INFLECTIVE
LANGUAGES](http://www.fit.vutbr.cz/research/groups/speech/publi/2009/mikolov_ic2009_nnlm_4.pdf)
  - [Hierarchical Probabilistic Neural Network Language Model](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.88.9794&rep=rep1&type=pdf)
  - [RNN Language Model](http://rnnlm.org/)

3. Word2Vec
  - [Efficient Estimation of Word Representations in
Vector Space](http://arxiv.org/pdf/1301.3781.pdf) 
  - [Distributed Representations of Words and Phrases
and their Compositionality](http://arxiv.org/pdf/1310.4546.pdf)
  - [hierarchical softmax](https://yinwenpeng.wordpress.com/2013/09/26/hierarchical-softmax-in-neural-network-language-model/)
  - [original google word2vec in C](https://code.google.com/p/word2vec/)
  - [gensim word2vec in python](http://radimrehurek.com/2013/09/deep-learning-with-word2vec-and-gensim/)
    - [optimization](http://radimrehurek.com/2013/09/word2vec-in-python-part-two-optimizing/)
    - [parallelizing](http://radimrehurek.com/2013/10/parallelizing-word2vec-in-python/)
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

4. Gensim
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

5. Related Topics
  - [from word2vec to doc2vec](http://eng.kifi.com/from-word2vec-to-doc2vec-an-approach-driven-by-chinese-restaurant-process/) 
  - [distributional semantics and word2vec](http://www.reddit.com/r/MachineLearning/comments/20my9s/from_word2vec_to_doc2vec_an_approach_driven_by/?utm_source=twitterfeed&utm_medium=twitter)
  - [From Word Embeddings To Document Distances](http://jmlr.org/proceedings/papers/v37/kusnerb15.pdf)
    - [WMD implementation](https://github.com/mkusner/wmd)
    - what about using FLANN with word2vec?
      - [FLANN](https://www.cs.ubc.ca/research/flann/uploads/FLANN/flann_manual-1.8.4.pdf)