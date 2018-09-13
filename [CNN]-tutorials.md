- references
  - [intuitive explanation of CNN](https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/)
  - [CNN tutorial in Korean](http://jtoday.tistory.com/m/75)
  - [develop ngram multichannel CNN for sentiment analysis](https://machinelearningmastery.com/develop-n-gram-multichannel-convolutional-neural-network-sentiment-analysis/?utm_content=bufferde1df&utm_medium=social&utm_source=linkedin.com&utm_campaign=buffer)
  - [Convolutional Neural Networks for Sentence Classification](https://arxiv.org/pdf/1408.5882.pdf)
  - [what do you mean by conv1d, conv2d, conv3d in CNN](https://stackoverflow.com/questions/42883547/what-do-you-mean-by-1d-2d-and-3d-convolutions-in-cnn/44628011)
  - [why does each filter learn different features in CNN](https://www.quora.com/Why-does-each-filter-learn-different-features-in-a-convolutional-neural-network)
  - [keras.js](https://transcranial.github.io/keras-js/#/)
  - [depth-wise separable convolution](https://towardsdatascience.com/types-of-convolutions-in-deep-learning-717013397f4d)
    - depth-wise(channel-wise) and point-wise convolution for parameters reduction
      - depth-wise convolution : [height, width, in_channels]
      - point-wise(1x1) convolution : [1, 1, in_channels, out_channels]
      - ex) parameters : 3x3x16x32 -> depth-wise(3x3x16) + point-wise(1x1x16x32)
      - [tf.nn.separable_conv2d()](https://www.tensorflow.org/api_docs/python/tf/nn/separable_conv2d)
      - [example code in qanet](https://github.com/NLPLearn/QANet/blob/master/layers.py)
      - for 2D input(ex, text processing)
```
LxD -> Lx1xD expand -> depth-wise -> point-wise
```

- implementations
  - [Implementing a CNN for Text Classification in TensorFlow](http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/)
  - [Implementing a sentence classification using Char level CNN & RNN](https://github.com/cuteboydot/Sentence-Classification-using-Char-CNN-and-RNN)