### Attention
  - mathematical definition [from](https://arxiv.org/pdf/1709.04696.pdf)
  ![attention_def1](https://raw.githubusercontent.com/dsindex/blog/master/images/attention_def1.png)
  ![attention_def2](https://raw.githubusercontent.com/dsindex/blog/master/images/attention_def2.png)
    - attention은 q, x(i), vector x를 가지고 정의된다. 즉, q가 vector x의 요소인 x(i) 각각에 어느정도 attention을 둬야하는지 수치로 계산하는 방법이라고 할 수 있다. 따라서, 관련도를 계산하는 score f(x(i), q)를 어떻게 정의하는 지가 중요하다.
    - score / alignment function
      - additive attention(MLP attention)
        - sigmoid(M1 * x(i) + M2 * q) = d-dimension
          - sigmoid 대신 tanh를 사용하는 경우도 많다.
        - 여기에 d-dimension w를 transpose해서 곱하면 scalar value 하나가 나온다.
        - 수식이 MLP 형태라서 MLP attention이라고 부르기도 한다.
      - multiplicative attention(dot-product attention)
        - M1 * x(i), M2 * q
        - 이 두개의 d-dimension을 dot-product하면 scalar value 하나가 얻어진다.
        - cosine similarity 혹은 dot-product attention이라고도 한다.
    - vector z를 attention vector 혹은 weight vector라고 하고, z(i) = f(x(i), q).
      - z(i)는 기본적으로 scalar value
      - z(i)는 softmax 연산으로 정규화된 이후, x(i)에 곱해져서 사용된다.
      - d-dimension x(i)의 모든 element에 z(i)가 곱해져서 ‘broadcasted’라고 언급됨.

  - [(tutorial) Memory,Attention,Sequence](https://towardsdatascience.com/memory-attention-sequences-37456d271992)
    - attention 개념과 additive / multiplicative attention 관련 이미지가 인상적이다. 앞서 설명한 정의 부분과 비교해보면 이해하기 좋다.
    ![additive_attention](https://raw.githubusercontent.com/dsindex/blog/master/images/additive_attention.png)
    ![multiplicative_attention](https://raw.githubusercontent.com/dsindex/blog/master/images/multiplicative_attention.png)

  - [(tutorial) Attention in seq2seq](https://talbaumel.github.io/blog/attention/)
    - seq2seq model에서 attention은 decoder의 hidden state h(i-1)과 encoder의 hidden state e(j) 사이에서 정의된다. 그림을 보면 알겠지만, 일반적인 additive attention을 사용했다.
    ![seq2seq_attention_machanism](https://raw.githubusercontent.com/dsindex/blog/master/images/seq2seq_attention_machanism.jpg)

  - [(tutorial) Transformer Attention is all you need](https://mchromiak.github.io/articles/2017/Sep/12/Transformer-Attention-is-all-you-need/#.WwZrNlOFPUI)

### Self-Attention
  - time-variant
    - [An Attentive Sequence Model for Adverse Drug Event Extraction from Biomedical Text](https://arxiv.org/pdf/1801.00625.pdf)
    - [DiSAN: Directional Self-Attention Network for RNN/CNN-Free Language Understanding](https://arxiv.org/pdf/1709.04696.pdf)
    - [Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf)
    - [Deep Semantic Role Labeling with Self-Attention](https://arxiv.org/pdf/1712.01586.pdf)
    - [Reinforced Mnemonic Reader for Machine Reading Comprehension](https://arxiv.org/abs/1705.02798)

  - time-invariant
    - [FEED-FORWARD NETWORKS WITH ATTENTION CAN SOLVE SOME LONG-TERM MEMORY PROBLEMS](http://colinraffel.com/publications/iclr2016feed.pdf)
    - [Neural Architectures for Fine-grained Entity Type Classification](https://arxiv.org/pdf/1606.01341.pdf)
    - [A STRUCTURED SELF-ATTENTIVE SENTENCE EMBEDDING](https://arxiv.org/pdf/1703.03130.pdf) 

### Multi-Dimensional Attention
  - [DiSAN: Directional Self-Attention Network for RNN/CNN-Free Language Understanding](https://arxiv.org/pdf/1709.04696.pdf)

### Multi-Headed Attention
  - [Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf)

  - [Deep Semantic Role Labeling with Self-Attention](https://arxiv.org/pdf/1712.01586.pdf)

  - [A STRUCTURED SELF-ATTENTIVE SENTENCE EMBEDDING](https://arxiv.org/pdf/1703.03130.pdf) 

### Re-Attention
  - [Reinforced Mnemonic Reader for Machine Reading Comprehension](https://arxiv.org/abs/1705.02798)
