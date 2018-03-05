#### basic notation

- [reference](https://github.com/dsindex/blog/wiki/%5Bneural-network%5D-neural-network-and-deep-learning)
```
논문이나 tensorflow같은 툴에서 neural net으로 forward, backward 계산할때, 
수식을 보면 notation이 헷갈릴때가 많다. 
input, output을 column vector로 간주할 때도 있고 row vector로 간주할 때도 있다. 
또한, weight matrix도 output을 row로 보는 경우도 있고 input을 row로 보는 경우도 있다. 
이렇게 볼때마다 다른 기술 방식에 대해 적응하기 위해서는 자신만의 이해 기준이 있어야하는데, 
나의 기준은 아래와 같다.

1. input, output, bias vector는 기본적으로 column vector

2. input -> weight matrix -> output 연결에서 matrix의 row는 output, column은 input이다.

즉, w(j, k)는 input의 k번째 node에서 output의 j번째 node로 연결
되는 weight이며, matrix에서 j-row, k-column을 참조하면 된다.

3. weight matrix는 기본적으로 output의 layer 번호와 연결된다.

즉, layer(l-1) -> w(l) -> layer(l)
이렇게 하면, forward는 아래와 같이 계산될 수 있다.

z(l) = w(l) * input(l-1) + bias(l)
output(l) = activation( z(l) )

backward propagation에서 error delta는

delta(l) = dot_product( w(l+1)T * delta(l+1) , activation'(z(l)) )

즉, back propagation에서만 w의 transpose를 사용한다.

만약 어떤 논문에서는 input을 row로 보고 output을 column으로 본다면 어떨까? 
그렇다면 forward 계산시에 transpose를 볼 수 있을 것이다.
z(l) = w(l)T * input(l-1) + bias(l)

transpose를 안쓴다면 
곱하기 순서를 바꾸면서 input, output, bias를 row vector로 본다는 의미이다.

z(l) = input(l-1) * w(l) + bias(l)

tensorflow에서 예를 들면 아래와 같다.

X = tf.placeholder("float", [None, 5]) # row : infinity, col : 5 for x
Y = tf.placeholder("float", [None, 3]) # row : infinity, col : 3 for y 
W = tf.Variable(tf.zeros([5,3])) # row : 5 for x, col : 3 for y
y = tf.nn.softmax(tf.matmul(X, W)) # softmax, (None x 5) * ( 5 x 3 )

만약, tf.matmul(W, X) 형태를 사용하고 싶다면
XT = tf.transpose(X)
WT = tf.transpose(W)
y = tf.nn.softmax(tf.matmul(WT, XT)) # softmax, (3 x 5) * (5 x None)
하지만, 별로 자연스럽지는 않다.
```

### mathematics

- BP1 ~ BP4
![nn_1](https://raw.githubusercontent.com/dsindex/blog/master/images/nn_1.jpeg)
![nn_2](https://raw.githubusercontent.com/dsindex/blog/master/images/nn_2.jpeg)
![nn_3](https://raw.githubusercontent.com/dsindex/blog/master/images/nn_3.jpeg)
![nn_4](https://raw.githubusercontent.com/dsindex/blog/master/images/nn_4.jpeg)
![four_equation](https://raw.githubusercontent.com/dsindex/blog/master/images/four_equation.png)
- cross entropy loss
![cross_entropy_loss](https://raw.githubusercontent.com/dsindex/blog/master/images/cross_entropy_loss.png)
![cross_entropy_loss_many_output](https://raw.githubusercontent.com/dsindex/blog/master/images/cross_entropy_loss_many_output.png)
- [derivative of softmax function](https://eli.thegreenplace.net/2016/the-softmax-function-and-its-derivative/)
![nn_5](https://raw.githubusercontent.com/dsindex/blog/master/images/nn_5.jpeg)
- [softplus function](https://sefiks.com/2017/08/11/softplus-as-a-neural-networks-activation-function/)
- regularization
![regularization](https://raw.githubusercontent.com/dsindex/blog/master/images/regularization.jpeg)
- convolutional neural network
![conv_1](https://raw.githubusercontent.com/dsindex/blog/master/images/conv_1.jpeg)
```python
def weight_variable(shape):
        initial = tf.truncated_normal(shape, stddev=0.1)
        return tf.Variable(initial)

def bias_variable(shape):
        initial = tf.constant(0.1, shape=shape)
        return tf.Variable(initial)

def conv2d(x, W):
        return tf.nn.conv2d(x, W, strides=[1, 1, 1, 1], padding='SAME')

def max_pool_2x2(x):
        return tf.nn.max_pool(x, ksize=[1, 2, 2, 1], strides=[1, 2, 2, 1], padding='SAME')

mnist = input_data.read_data_sets("./MNIST-data/", one_hot=True)
x = tf.placeholder(tf.float32, [None, 28*28])
x_image = tf.reshape(x, [-1,28,28,1])     # 784 -> 28 x 28 x 1
y_ = tf.placeholder(tf.float32, [None, 10])

# first convolutional layer
W_conv1 = weight_variable([5, 5, 1, 32]) # 5 x 5 receptive field, 1 input channel, 32 feature maps
b_conv1 = bias_variable([32])            # 32 feature maps's bias
h_conv1 = tf.nn.relu(conv2d(x_image, W_conv1) + b_conv1) # 28 x 28 x 1 -> 0-padding -> 32 x 32 x 1 -> conv -> 28 x 28 x 32
h_pool1 = max_pool_2x2(h_conv1)                          # 28 x 28 x 32 -> pool -> 14 x 14 x 32
# 0-padding : http://cs.stackexchange.com/questions/49658/convolutional-neural-network-example-in-tensorflow

# second convolutional layer
W_conv2 = weight_variable([5, 5, 32, 64]) # 5 x 5 receptive field, 32 input channel, 64 feature maps
b_conv2 = bias_variable([64])             # 64 feature maps's bias
h_conv2 = tf.nn.relu(conv2d(h_pool1, W_conv2) + b_conv2) # 14 x 14 x 32 -> 14 x 14 x 64
h_pool2 = max_pool_2x2(h_conv2)                          # 14 x 14 x 64 -> 7 x 7 x 64

* 입력이 [14,14,32]일 때, weight tensor가 [5,5,32,64]로 주어진다면, 
  - filter 1개당
    [5,5,32] receptive field에서 scalar value 1개를
    얻어내는 convolution 연산을 연속적으로 수행해서
    [14,14] feature map을 얻음
  - 이런 feature map이 64개이므로 [14, 14, 64]가 최종적인 output tensor
  - 즉, receptive field가 3차원이 된다는 점에서 차이가 있음
  - 그런데 어째서 tf.nn.conv2d()일까?
    https://stackoverflow.com/a/44628011/2289445
    https://www.tensorflow.org/api_docs/python/tf/nn/conv2d

* max-pooling은 보통 하나의 feature map에 대해서만 적용되어, 3차원으로 적용하지는 않는다.
  그래서, conv 이후 channel의 크기는 같고 width, height만 다름.
```

### matrix calculus you need for deep learning

- [matrix calculus](https://arxiv.org/pdf/1802.01528v2.pdf)