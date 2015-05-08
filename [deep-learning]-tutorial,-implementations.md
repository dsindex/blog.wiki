- tutorial
  - [best summary](http://www.toptal.com/machine-learning/an-introduction-to-deep-learning-from-perceptrons-to-deep-networks) i'd ever seen

- implementations
  - [libdeep](https://github.com/bashrc/libdeep)
    - `stacked autoencoder`(probably) c implementation 
    - easy to use
  - [deeplearning4j](http://deeplearning4j.org/)
    - how to install on linux
    ```
    install java (>= 7)
    install blas
    install maven
    clone https://github.com/deeplearning4j/deeplearning4j
    cd deeplearning4j
    ./setup.sh
    ```
    - how to test on linux
    ```
    git clone https://github.com/deeplearning4j/dl4j-0.0.3.3-examples
    cd dl4j-0.0.3.3-examples
    mvn clean install -DskipTests
    cd target
    java -cp deeplearning4j-examples-0.0.3.3.3-SNAPSHOT.jar org.deeplearning4j.iris.IrisExample
    ```
  - [caffe](http://caffe.berkeleyvision.org/)
  - [pylearn2](https://github.com/lisa-lab/pylearn2)

- etc
  - [how to set number of hidden neurons](http://stats.stackexchange.com/questions/181/how-to-choose-the-number-of-hidden-layers-and-nodes-in-a-feedforward-neural-netw)
