- tutorial
  - [introduction to deep learning](http://www.toptal.com/machine-learning/an-introduction-to-deep-learning-from-perceptrons-to-deep-networks)
  - [Deep Learning for NLP, stanford](http://nlp.stanford.edu/courses/NAACL2013/NAACL2013-Socher-Manning-DeepLearning.pdf)
  - [Deep Learning for NLP, lecture note 1](http://cs224d.stanford.edu/lecture_notes/LectureNotes1.pdf)
  - [Deep Learning for NLP, lecture note 2](http://cs224d.stanford.edu/lecture_notes/LectureNotes2.pdf)
  - [Deep Learning for NLP, lecture note 3](http://cs224d.stanford.edu/lecture_notes/LectureNotes3.pdf)
  - [Deep Learning for NLP, introduction to word embeddings](http://www.slideshare.net/roelofp/041114-dl-nlpwordembeddings)
    - [Machine Translation using RNN](https://github.com/dsindex/blog/wiki/%5Bmachine-translation%5D-introduction-to-machine-translation)
  - [RNN](http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-1-introduction-to-rnns/)
  - [LSTMs](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
  - [deep learning survey](http://www.cs.unm.edu/~pdevineni/papers/Mo.pdf)
  - [Restricted Boltzman Machine](http://en.wikipedia.org/wiki/Restricted_Boltzmann_machine)
  - [Gibbs Sampling](http://en.wikipedia.org/wiki/Gibbs_sampling)
    - [youtube 1](http://www.youtube.com/watch?v=QaojSzk7Hpw)
    - [youtube 2](http://www.youtube.com/watch?v=A8Jo6aQ8Lcg)
  - `GPU` and [`CUDA`](http://ko.wikipedia.org/wiki/CUDA)
    - [using gpu](http://deeplearning.net/software/theano/tutorial/using_gpu.html)
    - [optimizing RNN(LSTM) in cuDNN 5](https://devblogs.nvidia.com/parallelforall/optimizing-recurrent-neural-networks-cudnn-5/)
      - [LSTM.cu](https://github.com/parallel-forall/code-samples/blob/master/posts/rnn/LSTM.cu)
  - [Deep Learning,NLP,and Representations](http://colah.github.io/posts/2014-07-NLP-RNNs-Representations/)
  - Andrew Ng's lecture notes
    - [Supervised Learning](http://cs229.stanford.edu/notes/cs229-notes1.pdf)
    - [Generative Learning Algorithms](http://cs229.stanford.edu/notes/cs229-notes2.pdf)
    - [Support Vector Machines](http://cs229.stanford.edu/notes/cs229-notes3.pdf)
    - [Learning Theory](http://cs229.stanford.edu/notes/cs229-notes4.pdf)
    - [Regularization and Model Selection](http://cs229.stanford.edu/notes/cs229-notes5.pdf)
    - [The perceptron and large margin classifiers](http://cs229.stanford.edu/notes/cs229-notes6.pdf)
  - etc
    - [must reading machine learning stuffs](http://sebastianraschka.com/blog/index.html)
    - [Multilayer Perceptron - dtreg.com](http://www.dtreg.com/mlfn.htm)
    - [Multilayer Perceptron - deeplearning.net](http://deeplearning.net/tutorial/mlp.html)
    - [Gradient Descent and Linear Regression](http://spin.atomicobject.com/2014/06/24/gradient-descent-linear-regression/)
    - [Gradient Descent vs Stochastic Gradient Descent](http://www.quora.com/Whats-the-difference-between-gradient-descent-and-stochastic-gradient-descent)
    - [Word Embedding](http://colah.github.io/posts/2014-07-NLP-RNNs-Representations/)
    - [A Neural Probabilistic Language Model](http://jmlr.org/papers/volume3/bengio03a/bengio03a.pdf)
    - [NEURAL NETWORK BASED LANGUAGE MODELS FOR HIGHLY INFLECTIVE
LANGUAGES](http://www.fit.vutbr.cz/research/groups/speech/publi/2009/mikolov_ic2009_nnlm_4.pdf)
    - [Hierarchical Probabilistic Neural Network Language Model](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.88.9794&rep=rep1&type=pdf)
    - [RNN Language Model](http://rnnlm.org/)
    - [Neural Generative Question Answering](https://arxiv.org/abs/1512.01337)

- implementations
  - [libdeep](https://github.com/bashrc/libdeep)
    - `stacked autoencoder`(probably) c implementation 
    - easy to use
  - [deeplearning4j](http://deeplearning4j.org/)
    - how to install
    ```
    install java (>= 7)
    install blas
    install maven
    clone https://github.com/deeplearning4j/deeplearning4j
    cd deeplearning4j
    ./setup.sh
    ```
    - how to test
    ```
    git clone https://github.com/deeplearning4j/dl4j-0.0.3.3-examples
    cd dl4j-0.0.3.3-examples
    mvn clean install -DskipTests
    cd target
    java -cp deeplearning4j-examples-0.0.3.3.3-SNAPSHOT.jar org.deeplearning4j.iris.IrisExample
    ```
  - [tensorflow](https://www.tensorflow.org/)
    - how to install
      - use docker image in OSX or Ubuntu
    - [simple tutorial](https://gist.github.com/haje01/202ac276bace4b25dd3f)
    - [tutorial video for korean](http://hunkim.github.io/ml/)
      - [codes](https://github.com/dsindex/tensorflow)
    - [mnist example](https://codeonweb.com/@jkshin/tensorflow-mnist-example)
    - [keras](https://github.com/fchollet/keras)
      - [mlp example with tensorflow backend](https://github.com/dsindex/blog/blob/master/keras_mlp.py)
      ```
      vi ~.keras/keras.json
      {"epsilon": 1e-07, "floatx": "float32", "backend": "tensorflow"}
      ```
  - [theano](https://github.com/dsindex/blog/wiki/%5Btheano%5D--Deep-Learning,-Jumpto-with-Theano)
    - [keras](https://github.com/fchollet/keras)
      - [documentation](http://keras.io/)
      - how to install
      ```
      HDF5 https://www.hdfgroup.org/HDF5/release/obtainsrc.html#conf
        ./configure --prefix=/usr/local
        ld.so.conf <- /usr/local/hdf5/lib
        * reference : https://januverma.wordpress.com/2014/07/08/hdf5-to-json-converter-in-python/
      pip install h5py
      theano
      pyyaml
      ```
    - [theano-rnn](https://github.com/gwtaylor/theano-rnn)
    - [pylearn2](https://github.com/lisa-lab/pylearn2)
      - how to install
      ```
      install theano
      install pyYAML
      git clone https://github.com/lisa-lab/pylearn2.git
      su -
      python setup.py develop
      ```
      - how to test
      ```
      export export PYLEARN2_DATA_PATH=$(your_home)/pylearn2/data
      cd ~/pylearn2/pylearn2/scripts/datasets
      python download_mnist.py
      cd ~/pylearn2/pylearn2/scripts/tutorials/softmax_regression/tests
      python test_softmaxreg.py
      cd ~/pylearn2/pylearn2/scripts/tutorials/multilayer_perceptron/tests
      python test_mlp.py
      cd ~/pylearn2/pylearn2/scripts/tutorials/stacked_autoencoders/tests
      python test_dae.py
      cd ~/pylearn2/pylearn2/scripts/tutorials/convolutional_network/tests
      python test_convnet.py
      ```
      - how to use with CSV
      ```
      see http://fastml.com/pylearn2-in-practice/
      git clone https://github.com/zygmuntz/pylearn2-practice.git
      cd pylearn2-practice
      export PYTHONPATH=$PYTHONPATH:.
      export THEANO_FLAGS=device=cpu
      python ~/pylearn2/pylearn2/scripts/train.py adult.yaml
      python predict.py softmax_regression_best.pkl adult/test.csv predictions.txt
      ```
  - [caffe](http://caffe.berkeleyvision.org/)

- etc
  - [how to set number of hidden neurons](http://stats.stackexchange.com/questions/181/how-to-choose-the-number-of-hidden-layers-and-nodes-in-a-feedforward-neural-netw)
  - [awesome RNN](https://github.com/kjw0612/awesome-rnn)