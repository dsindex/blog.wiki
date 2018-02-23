- [my own collection of tutorial codes for tensorflow](https://github.com/dsindex/tensorflow)

- loss
```python
# multi class classification
prediction = tf.nn.softmax(output)
cross_entropy = -tf.reduce_sum(target * tf.log(tf.clip_by_value(prediction,1e-10,1.0)))

softmax 이후 log likelihood loss를 사용하는 것이 일반적이지만, 개념적으로 cross-entropy를 사용해도 수식은 동일.

# multi class classification
* https://www.tensorflow.org/api_docs/python/tf/nn/softmax_cross_entropy_with_logits
cross_entropy = tf.nn.softmax_cross_entropy_with_logits()
loss = tf.reduce_mean(cross_entropy)

# multi class, multi label classification
* https://www.tensorflow.org/api_docs/python/tf/nn/sigmoid_cross_entropy_with_logits
cross_entropy  = tf.nn.sigmoid_cross_entropy_with_logits(labels = train_label, logits = output)

multi-class multi-label 문제를 풀 경우 사용. 
tf.reduce_mean()은 사용하지 않는다.

# multi class, sequence classification
* https://www.tensorflow.org/api_docs/python/tf/contrib/seq2seq/sequence_loss
sequence_loss = tf.contrib.seq2seq.sequence_loss(logits=outputs, targets=Y, weights=weights)
loss = tf.reduce_mean(sequence_loss)

LSTM 등을 사용해서 sequence tagging하는 경우, 두 리스트에서 같은 index간 loss를 계산하고 평균하는 방식.

```
