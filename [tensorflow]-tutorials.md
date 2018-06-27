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

  * sess.run([mul, intermed])은 각각의 operator를 순차적으로 실행한다. mul을 계산하기 위해서 이미 intermed를 계산하긴 했지만, 
    다시 intermed 계산을 요청했으므로 다시 계산을 한다. 하지만, intermed는 input2, input3의 상수합이므로 항상 고정이다.
    만약, input2, input3가 variable이고 mul의 computation graph상에서 업데이트된다면, intermed값은 두번째 실행에서 달라질 수 있다.
  ```

### etc

- tensordot
  - https://stackoverflow.com/questions/43067338/tensor-multiplication-in-tensorflow

- loss(cost)
```
# multi class classification
prediction = tf.nn.softmax(output)
cross_entropy = -tf.reduce_sum(target * tf.log(tf.clip_by_value(prediction,1e-10,1.0)))

softmax 이후 log likelihood loss를 사용하는 것이 일반적이지만, 개념적으로 cross-entropy를 사용해도 수식은 동일.
```

```
# multi class classification
* https://www.tensorflow.org/api_docs/python/tf/nn/softmax_cross_entropy_with_logits
cross_entropy = tf.nn.softmax_cross_entropy_with_logits(labels=train_label, logits=output)
loss = tf.reduce_mean(cross_entropy)

logits : [batch_size, num_classes]

labels : [batch_size, num_classes]

return은 각 example별 softmax cross entropy loss를 계산해둔 [batch_size]

* softmax cross entropy loss는 위쪽에서 언급한 `-tf.reduce_sum(target * tf.log(prediction))` 수식을
  적용해서 계산한다고 보면 될 것 같다. 단, target, prediction은 tf.nn.softmax() 적용되어 probability distribution으로
  변경된 이후에 사용될 것이다. 

* 위에서 labels에는 one-hot labels가 들어가게 되는데, one-hot으로 변경하고 적용하는 과정을 한번에 처리하는 방법은
https://www.tensorflow.org/api_docs/python/tf/losses/softmax_cross_entropy
onehot_labels = tf.one_hot(indices=tf.cast(labels, tf.int32), depth=10)
loss = tf.losses.softmax_cross_entropy(onehot_labels=onehot_labels, logits=logits)

  =>

https://www.tensorflow.org/api_docs/python/tf/losses/sparse_softmax_cross_entropy
loss = tf.losses.sparse_softmax_cross_entropy(labels=labels, logits=logits)
```

```
# multi class, multi label classification
* https://www.tensorflow.org/api_docs/python/tf/nn/sigmoid_cross_entropy_with_logits
cross_entropy  = tf.nn.sigmoid_cross_entropy_with_logits(labels = train_label, logits = output)
loss = tf.reduce_mean(cross_entropy)

logits : [num_classes], ex) float vector

lables : [num_classes], ex) float vector

return은 component-wise logistic loss(binary cross-entropy) vector라고 보면 된다. 
따라서, reduce해서 scalar 값으로 만들어준다. 
```

```
# multi class, sequence classification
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