### tutorial code

- [tutorial](https://github.com/dsindex/tensorflow)

### basic

- data types

  - constant
  ```
  one = tf.constant(1)
  input1 = tf.constant(3.0)
  ```

  - variable
  ```
  state = tf.Variable(0, name="counter")
  W1 = tf.Variable(tf.random_uniform([1], -1.0, 1.0), name="W1")

  * tf.random_uniform(shape, min, max, dtype=float32)
    shape : 1-D (vector)
    min, max : 0-D (scalar)
    dtype : 'float16, float32, float64, int32, int64'
  ```

- operators

  - add and assign
  ```
  state = tf.Variable(0, name="counter") # state = 0
  one = tf.constant(1)                   # one = 1
  new_value = tf.add(state, one)         # new_value = state + one
  update = tf.assign(state, new_value)   # state = new_value
  init_op = tf.global_variables_initializer()
  with tf.Session() as sess:
      sess.run(init_op)
      print 'state : {}, one : {}'.format(sess.run(state), sess.run(one))
      print 'new_value : {}, update : {}'.format(sess.run(new_value), sess.run(update))
      print 'state : {}'.format(sess.run(state))
      for _ in range(3):
        sess.run(update)
        print 'state : {}'.format(sess.run(state))

  state : 0, one : 1
  new_value : 1, update : 1
  state : 1
  state : 2
  state : 3
  state : 4

  * 일반적은 프로그래밍 언어와는 다른 computation graph 실행 대한 기본적인 컨셉을 확인 할 수 있다.
  ```

  - multiply
  ```
  input1 = tf.constant(3.0)
  input2 = tf.constant(2.0)
  input3 = tf.constant(5.0)
  intermed = tf.add(input2, input3)
  mul = tf.multiply(input1, intermed)
  with tf.Session() as sess:
      result = sess.run([mul, intermed])
      print '[mul, intermed] = [%s, %s]' % (result[0], result[1])
  
  [mul, intermed] = [21.0, 7.0]

  * sess.run([mul, intermed])은 각각의 operator를 순차적으로 실행한다. 
    mul을 계산하기 위해서 이미 intermed를 계산하긴 했지만, 
    다시 intermed 계산을 요청했으므로 다시 계산을 한다. 
    하지만, intermed는 input2, input3의 상수합이므로 항상 고정이다.
    만약, input2, input3가 variable이고 mul의 computation graph상에서 
    업데이트된다면, intermed값은 두번째 실행에서 달라질 수 있다.
  ```

  - placeholder
  ```
  input1 = tf.placeholder(tf.float32)
  input2 = tf.placeholder(tf.float32)
  output = tf.multiply(input1, input2)
  with tf.Session() as sess:
      ret = sess.run([output], feed_dict={input1:7., input2:2.})
      print type(ret)
      print ret

  <type 'list'>
  [14.0]

  with tf.Session() as sess:
      ret = sess.run([output], feed_dict={input1:[7.], input2:[2.]})
      print type(ret)
      print ret

  <type 'list'>
  [array([ 14.], dtype=float32)]

  * placeholder를 사용하면, runtime에 데이터를 받아서 computation graph에 사용 가능하다.
  * placeholder의 입력으로 list을 주면, tf.multiply()는 element-wise 곱을 수행한다. 
    즉, [7.0] x [2.0] => [14.0]
  * 만약에 input1, input2의 shape이 (n)이라면 길이가 n인 두개의 vector를 
    element-wise 곱하는 셈이다.
  * np.multiply()와 같은 동작을 한다.  

  x = tf.placeholder(tf.float32, shape=(1024))
  y = tf.multiply(x, x)
  with tf.Session() as sess:
      rand_array = np.random.rand(1024)
      ret = sess.run(y, feed_dict={x: rand_array})
      print type(ret)
      print ret

  <type 'numpy.ndarray'>
  [ 0.15273468  0.69215459  0.86456978 ...,  0.0014212   0.45116359
    0.53765297]
  ```

  - transpose
  ```
  기본적으로 2-D tensor에서 perm=[1,0]이다. 
  즉, n-D tensor에서는 perm=[n-1, n-2, .., 1, 0]
  예를 들면, 
  (2,3) -> (3,2) with perm=[1,0]
  (2,2,3) -> (3, 2, 2) with perm=[2,1,0]

  x = tf.constant([[1, 2, 3], [4, 5, 6]])
  tf.transpose(x)  # [[1, 4]
                   #  [2, 5]
                   #  [3, 6]]

  tf.transpose(x, perm=[1, 0])  # [[1, 4]
                                #  [2, 5]
                                #  [3, 6]]

  x = tf.constant([[[ 1,  2,  3],
                    [ 4,  5,  6]],
                   [[ 7,  8,  9],
                    [10, 11, 12]]])

  tf.transpose(x, perm=[0, 2, 1])  # [[[1,  4],
                                   #   [2,  5],
                                   #   [3,  6]],
                                   #  [[7, 10],
                                   #   [8, 11],
                                   #   [9, 12]]]

  perm을 [0,2,1]로 설정한 위와 같은 경우를 해석해보면, 첫번째 차원은 그대로 두고, 
  그 아래쪽 차원에 대해서만 transpose 하라는 의미로 해석하면 된다. 
  ```

  - matmul
  ```
  x = tf.placeholder(tf.float32, shape=(1024, 512))
  x_t = tf.transpose(x)
  y = tf.matmul(x, x_t)
  with tf.Session() as sess:
      rand_array = np.random.rand(1024, 512)
      ret = sess.run(y, feed_dict={x: rand_array})
      print y
      print type(ret)
      print ret

  Tensor("MatMul:0", shape=(1024, 1024), dtype=float32)
  <type 'numpy.ndarray'>
  [[ 172.12255859  124.87621307  134.43304443 ...,  129.57463074
     131.86819458  130.65335083]
   [ 124.87621307  163.84048462  128.93688965 ...,  124.59474945
     130.38475037  126.66072845]
   [ 134.43304443  128.93688965  181.96081543 ...,  127.32913971
     129.78352356  132.991745  ]
   ...,
   [ 129.57463074  124.59474945  127.32913971 ...,  163.7043457   126.32941437
     123.82479858]
   [ 131.86819458  130.38475037  129.78352356 ...,  126.32941437
     175.18145752  132.46318054]
   [ 130.65335083  126.66072845  132.991745   ...,  123.82479858
     132.46318054  172.30285645]]

  * nxm, mxk matrix를 곱하는 연산을 수행한다. 결과는 nxk matrix가 된다. 
  * np.dot()와 같은 동작을 한다.
  ```

  - dot product of two vectors
  ```
  x = tf.placeholder(tf.float32, shape=(1024))
  y = tf.placeholder(tf.float32, shape=(1024))
  s = tf.reduce_sum(tf.multiply(x, y))
  with tf.Session() as sess:
      rand_array1 = np.random.rand(1024)
      rand_array2 = np.random.rand(1024)
      ret = sess.run(s, feed_dict={x: rand_array1, y: rand_array2})
      print type(ret)
      print ret

  <type 'numpy.float32'>
  251.711
  ```

  - reshape
  ```
  # tensor 't' is [1, 2, 3, 4, 5, 6, 7, 8, 9]
  # tensor 't' has shape [9]
  reshape(t, [3, 3]) ==> [[1, 2, 3],
                          [4, 5, 6],
                          [7, 8, 9]]

  # tensor 't' is [[[1, 1], [2, 2]],
  #                [[3, 3], [4, 4]]]
  # tensor 't' has shape [2, 2, 2]
  reshape(t, [2, 4]) ==> [[1, 1, 2, 2],
                          [3, 3, 4, 4]]

  # tensor 't' is [[[1, 1, 1],
  #                 [2, 2, 2]],
  #                [[3, 3, 3],
  #                 [4, 4, 4]],
  #                [[5, 5, 5],
  #                 [6, 6, 6]]]
  # tensor 't' has shape [3, 2, 3]
  # pass '[-1]' to flatten 't'
  reshape(t, [-1]) ==> [1, 1, 1, 2, 2, 2, 3, 3, 3, 4, 4, 4, 5, 5, 5, 6, 6, 6]

  # -1 can also be used to infer the shape

  # -1 is inferred to be 9:
  reshape(t, [2, -1]) ==> [[1, 1, 1, 2, 2, 2, 3, 3, 3],
                           [4, 4, 4, 5, 5, 5, 6, 6, 6]]
  # -1 is inferred to be 2:
  reshape(t, [-1, 9]) ==> [[1, 1, 1, 2, 2, 2, 3, 3, 3],
                           [4, 4, 4, 5, 5, 5, 6, 6, 6]]
  # -1 is inferred to be 3:
  reshape(t, [ 2, -1, 3]) ==> [[[1, 1, 1],
                                [2, 2, 2],
                                [3, 3, 3]],
                               [[4, 4, 4],
                                [5, 5, 5],
                                [6, 6, 6]]]

  # tensor 't' is [7]
  # shape `[]` reshapes to a scalar
  reshape(t, []) ==> 7

  * reshape는 일단 flatten을 한 다음([-1]), 
    다른 shape로 변형하는 방식으로 생각하는게 편하다. 
  ```

  - dot product of two vectors using matmul 
  ```
  * 위에서 나온 dot product 문젤를 tf.matmul()로 해결해보자. 
    그러려면 우선 x, y를 각각 matrix로 reshape()해야한다. 
 
  x = tf.placeholder(tf.float32, shape=(1024))
  print x
  x_mat = tf.reshape(x, [1, -1])
  print x_mat
  y = tf.placeholder(tf.float32, shape=(1024))
  print y
  y_mat = tf.reshape(y, [-1, 1])
  print y_mat
  s = tf.matmul(x_mat, y_mat)
  print s
  with tf.Session() as sess:
      rand_array1 = np.random.rand(1024)
      rand_array2 = np.random.rand(1024)
      ret = sess.run(s, feed_dict={x: rand_array1, y: rand_array2})
      print type(ret)
      print ret

  Tensor("Placeholder_6:0", shape=(1024,), dtype=float32)
  Tensor("Reshape:0", shape=(1, 1024), dtype=float32)
  Tensor("Placeholder_7:0", shape=(1024,), dtype=float32)
  Tensor("Reshape_1:0", shape=(1024, 1), dtype=float32)
  Tensor("MatMul_1:0", shape=(1, 1), dtype=float32)
  <type 'numpy.ndarray'>
  [[ 258.30877686]]

  * 1x1 matrix가 결과값이라서 위와 같이 ndarray로 나오게 된다. 
    이를 하나의 scalar 값으로 얻어내려면
    scalar = tf.reshape(s, [])
  ```

  - stack and unstack
  ```
  * stack
  x = tf.constant([1, 4])
  y = tf.constant([2, 5])
  z = tf.constant([3, 6])
  tf.stack([x, y, z])  # [[1, 4], [2, 5], [3, 6]] (Pack along first dim.)
  tf.stack([x, y, z], axis=1)  # [[1, 2, 3], [4, 5, 6]]

  stack은 list of tensor를 하나의 tensor로 묶어준다는 개념으로 이해하면 편하다. 
  
  * unstack
  var2 = tf.Variable([[1,2,3],[4,5,6]],tf.int32)
  var3 = tf.unstack(var2)
  var2: [[1 2 3]
         [4 5 6]]
  var3: [array([1, 2, 3], dtype=int32), array([4, 5, 6], dtype=int32)]

  unstack은 stack과는 반대로, tensor를 list of tensor로 쪼갠다는 개념으로 이해해야한다. 

  주로 아래와 같은 코드에서 사용된다. 
  self.input_data = tf.placeholder(tf.float32, [None, args.sentence_length, args.word_dim])
  output, _, _ = tf.contrib.rnn.static_bidirectional_rnn(fw_cell, bw_cell,
                                               tf.unstack(tf.transpose(self.input_data, perm=[1, 0, 2])),
                                               dtype=tf.float32, sequence_length=self.length)

  여기서 tf.unstack(tf.transpose(self.input_data, perm=[1, 0, 2]))
  이것의 의미를 파악해보자. 
  rnn의 입력 포맷은 '[None, args.sentence_length, args.word_dim]'를 그대로 넣으면 안되고, 
  timestep 별로 묶어야한다. 즉, [args.sentence_length, None, args.word_dim]
  이런 shape로 변경을 하기 위해서는 axis-2는 그대로 두고 axis-0,axis-1을 바꾸면 된다. 
  transpose 결과에 대해 tf.unstack()을 적용하면 args.sentence_length 개의 array를 갖는 list가 생성된다.  
  list = [array([None, args.word_dim]), ..., array([None, args.word_dim)]

  output의 shape를 잠깐 알아보면, list of [None, 2*rnn_size](list의 사이즈는 args.sentence_length)

  output은 stack, transpose, reshape를 사용해서 변형될 수 있는데, 
  rnn의 입력으로 사용할때, 포맷을 변경했으니 다시 원상복구 시켜준다는 개념으로 이해하면 된다. 
  output = tf.reshape(tf.transpose(tf.stack(output), perm=[1, 0, 2]), [-1, 2 * args.rnn_size])
  
  tf.stack(output) -> [args.sentence_length, None, 2*args.rnn_size]
  tf.transpose(..., perm=[1,0,2]) -> [None, args.sentence_length, 2*args.rnn_size]
  tf.reshape(..., [-1, 2*args.rnn_size]) -> [None, 2*args.rnn_size] 

  ```

  - sign, reduce_max, abs, reduce_sum, cast
  ```
  * 아래와 같은 코드에서 사용된다. 
  self.input_data = tf.placeholder(tf.float32, [None, args.sentence_length, args.word_dim])
  words_used_in_sent = tf.sign(tf.reduce_max(tf.abs(self.input_data), reduction_indices=2))
  self.length = tf.cast(tf.reduce_sum(words_used_in_sent, reduction_indices=1), tf.int32)

  * abs 
  x = tf.constant([1, -4])
  tf.abs(x) ->[1, 4]

  * reduce_max
  y = tf.constant([ [ [2, 5],
                      [3, 4],
                      [5, 7] ],
                    [ [1, -1],
                      [0, 4],
                      [9, 3] ] ])
  tf.reduce_max(y, reduction_indices=0)
  [[2 5]
   [3 4]
   [9 7]]
  tf.reduce_max(y, reduction_indices=1)
  [[5 7]
   [9 4]]
  tf.reduce_max(y, reduction_indices=2)
  [[5 4 7]
   [1 4 9]]
  
  * sign
  tf.sign(tf.reduce_max(y, reduction_indices=2))
  [[1 1 1]
   [1 1 1]]
 
  tf.sign([-1, -0.2, 0.3])
  [-1. -1.  1.]

  * reduce_sum
  tf.reduce_sum(tf.sign(tf.reduce_max(y, reduction_indices=2)),reduction_indices=1)
  [3 3]
  tf.reduce_sum(tf.sign(tf.reduce_max(y, reduction_indices=2)),reduction_indices=0)
  [[2 2 2]]
  
  x = tf.constant([[1, 1, 1], [1, 1, 1]])
  tf.reduce_sum(x)  # 6
  tf.reduce_sum(x, 0)  # [2, 2, 2] ; reduce([[1, 1, 1], [1, 1, 1]]) -> [1, 1, 1] + [1, 1, 1]
  tf.reduce_sum(x, 1)  # [3, 3] ; reduce([1,1,1]) -> 1 + 1 + 1
  tf.reduce_sum(x, 1, keepdims=True)  # [[3], [3]]
  tf.reduce_sum(x, [0, 1])  # 6

  y = tf.constant([ [ [2, 5],
                      [3, 4],
                      [5, 7] ],
                    [ [1, -1],
                      [0, 4],
                      [9, 3] ] ])
  tf.reduce_sum(y, reduction_indices=1)
  [[10 16]
   [10  6]]
  tf.reduce_sum(y, reduction_indices=0)
  [[ 3  4]
   [ 3  8]
   [14 10]]

  * cast
  tf.cast(tf.reduce_sum(tf.sign(tf.reduce_max(y, reduction_indices=2)),reduction_indices=1),tf.int32)
  [3 3]
  ```

  - truncated_normal
  ```
  예를 들어서, 아래와 같이 [in_size, out_size] weight matrix를 초기화해서 variable로 리턴하는 함수를 생각해보자. 

  def weight_and_bias(in_size, out_size):
      weight = tf.truncated_normal([in_size, out_size], stddev=0.01)
      bias = tf.constant(0.1, shape=[out_size])
      return tf.Variable(weight), tf.Variable(bias)

  truncated_normal()은 shape에 맞는 tensor를 생성하고
  'truncated normal distribution'으로 random 생성해서 초기화 시킨다.
  ```

  - softmax
  ```
  예를 들어, 아래와 같은 코드에서 softmax는 입력으로 'logits=[None, args.class_size]'를 받는다. 
  'axis=-1'이 default 값이므로, 'args.class_size'에 softmax가 적용된다고 이해하면 된다. 
  
  weight, bias = self.weight_and_bias(2 * args.rnn_size, args.class_size)
  output = tf.reshape(tf.transpose(tf.stack(output), perm=[1, 0, 2]), [-1, 2 * args.rnn_size])
  # [None, 2*args.rnn_size] x [2*args.rnn_size, args.class_size]  -> [None, args.class_size]
  prediction = tf.nn.softmax(tf.matmul(output, weight) + bias)
  self.prediction = tf.reshape(prediction, [-1, args.sentence_length, args.class_size])
  ```

### loss

 - multi class classification 1
```
prediction = tf.nn.softmax(output)
cross_entropy = -tf.reduce_sum(target * tf.log(tf.clip_by_value(prediction,1e-10,1.0)))

softmax 이후 log likelihood loss를 사용하는 것이 일반적이지만, 
개념적으로 cross-entropy를 사용해도 수식은 동일.
```

- multi class classification 2
```
* https://www.tensorflow.org/api_docs/python/tf/nn/softmax_cross_entropy_with_logits
cross_entropy = tf.nn.softmax_cross_entropy_with_logits(labels=train_label, logits=output)
loss = tf.reduce_mean(cross_entropy)

logits : [batch_size, num_classes]

labels : [batch_size, num_classes]

return은 각 example별 softmax cross entropy loss를 계산해둔 [batch_size]

* softmax cross entropy loss는 위쪽에서 언급한 
  `-tf.reduce_sum(target * tf.log(prediction))` 수식을 적용해서 계산한다고 보면 될 것 같다. 
  단, target, prediction은 tf.nn.softmax() 적용되어 probability distribution으로
  변경된 이후에 사용될 것이다. 

* 위에서 labels에는 one-hot labels가 들어가게 되는데, one-hot으로 변경하고 적용하는 과정을 한번에 처리하는 방법은
https://www.tensorflow.org/api_docs/python/tf/losses/softmax_cross_entropy
onehot_labels = tf.one_hot(indices=tf.cast(labels, tf.int32), depth=10)
loss = tf.losses.softmax_cross_entropy(onehot_labels=onehot_labels, logits=logits)

  =>

https://www.tensorflow.org/api_docs/python/tf/losses/sparse_softmax_cross_entropy
loss = tf.losses.sparse_softmax_cross_entropy(labels=labels, logits=logits)
```

- multi class, multi label classification
```
* https://www.tensorflow.org/api_docs/python/tf/nn/sigmoid_cross_entropy_with_logits
cross_entropy  = tf.nn.sigmoid_cross_entropy_with_logits(labels = train_label, logits = output)
loss = tf.reduce_mean(cross_entropy)

logits : [num_classes], ex) float vector

lables : [num_classes], ex) float vector

return은 component-wise logistic loss(binary cross-entropy) vector라고 보면 된다. 
따라서, reduce해서 scalar 값으로 만들어준다. 
```

- multi class, sequence classification
```
* https://www.tensorflow.org/api_docs/python/tf/contrib/seq2seq/sequence_loss
sequence_loss = tf.contrib.seq2seq.sequence_loss(logits=outputs, targets=Y, weights=weights)
loss = sequence_loss

logits : [batch_size, sequence_length, num_decoder_symbols]
  => ex) (?, 3, 2)
         [ 
           [ [0.4, 0.6], [0.7, 0.3], [0.8, 0.2] ],
           [ [0.6, 0.4], [0.3, 0.7], [0.1, 0.9] ],
         ]   
targets : [batch_size, sequence_length]
  => ex) (?, 3)
         [ [1, 0, 0],
           [0, 1, 1],
         ] 

(1) average_across_timesteps=True, average_across_batch=False
  - 각각의 outputs[i]에 대해서 binary cross-entropy를 계산
  - return은 결국 [batch_size]
(2) average_across_timesteps=True, average_across_batch=True
  - 위 (1)번 처럼 계산한 이후, batch_size로 평균해주는 방식
  - default 설정이고 return은 결국 scalar 값이다.
```