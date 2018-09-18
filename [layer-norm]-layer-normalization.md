- layer normalization
  - [Layer Normalization(original paper)](https://arxiv.org/pdf/1607.06450.pdf)
  - [Weight Normalization and Layer Normalization Explained ](http://mlexplained.com/2018/01/13/weight-normalization-and-layer-normalization-explained-normalization-in-deep-learning-part-2/)

- implementation
  - [layer_norm() in tensorflow](https://www.tensorflow.org/api_docs/python/tf/contrib/layers/layer_norm)
    - normalize [begin_norm_axis ~ R-1] dimensions
  - [transformer/modules.py](https://github.com/Kyubyong/transformer/blob/master/modules.py)
    - normalize [R-1] dimension only
    ![layer_norm_timesteps](https://raw.githubusercontent.com/dsindex/blog/master/images/layer_norm_timesteps.png)