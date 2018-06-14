- [my own collection of tutorial codes for tensorflow](https://github.com/dsindex/tensorflow)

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