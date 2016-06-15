- Neural Generative Question Answering
   - https://arxiv.org/abs/1512.01337

- Simple and Accurate Dependency Parsing Using Bidirectional LSTM Feature Representations
  - http://arxiv.org/abs/1603.04351

- 위 논문들을 살펴보면 공통적으로 사용되는 테크닉이 있습니다. 바로 단어를 vector로 표현하는 건데요. 단순한 word embedding 기법과는 다르게 context 정보까지 포함해서 vector로 만들어줍니다. 

- 대략적인 방법은 아래와 같습니다.
```
sent    = '백두산의 높이가 얼마인가요?'
triples = (백두산, 높이, 2750m)
           (백두산, 최고봉, 장군봉)
           (백두산, 천지 둘레길이, 14.4km)
           (백두산, 중국이름, 장백산)
           ....

1. 우선 sent에 대해서 bidirectional LSTM 구성
    out    :  백두산  의   높이  가  얼마  이  ㄴ가요  ?   </s>
    state  :  s1   s2  s3  s4  s5  s6  s7  s8  s9   s10
    in     :  <s>  백두산 의  높이 가  얼마  이 ㄴ가요 ?  </s>

    next token을 prediction하는 LSTM과 역으로 prev token을 prediction하는 LSTM을 
    구성하면 최종적으로 하나의 token에 대해서 두개의 state를 얻을 수 있음
    이 state들은 결국 vector인데 concat하면 token에 대한 문맥을 표현하는
    vector를 만들 수 있다. 
    in[i] -> blstm_vecotr[i]

2. word2vec 등을 이용해서 위에서 언급한 모든 input token에 대한 word embedding 계산
    즉, in[i] -> word_embedding[i]
    이 vector는 해당 token의 일반적인 의미를 표현한다. 

3. token vocabulary(여기서는 형태소사전)를 참조해서 token에 대한 one-hot vecotr 표현
    즉, in[i] -> one_hot[i]

4. 위에서 얻은 모든 vector들을 concat
    in[i] -> concat(blstm_vector[i], word_embedding[i], one_hot[i])
    이 vector는 결국 token의 global meaning, context 등의 정보를 전부 포함하게 된다. 

5. 우리가 하려고 하는 작업이 sent가 들어왔을 때, 가장 유사한 triple이 무엇인지 알고자 하는 것이라면?

6. triple에 대해서도 비슷하게 vector로 표현한다. 
   간단히 word2vec을 이용해서 word embedding을 계산하고 
   (백두산, 높이) -> concat(word_embedding[백두산], word_embedding[높이])

7. 여기까지 오면 주어진 문제에 대해서 모든 것이 vector로 표현된다. 
    sent -> v
    triples -> t1, t2,t3, .....
 
8. 학습데이터를 만들 기 위해서 sent와 triples 사이 매칭된 경우에 대해서 1, 
    그렇지 않으면 0으로 표현한다. 

9. 그러면 결국 (v, t1, 1), (v, t2, 0), (v, t3, 0), .....
    이런식으로 학습데이터가 만들어 진다. 

10. 만들고자 하는 모델은 (v, t(j)) -> function -> [0, 1]

11. 위 function을 학습하기 위해서 CNN을 사용한다. 

12. CNN 구성
    - input layer에서는 v와 t를 concat해서 표현한다. 
    - 몇 단계의 conv, max-pooling layer를 쌓고
    - 마지막에 fully-connected neural net(MLP 등)을 올린다. 
    - output layer는 0 혹은 1을 출력한다. 
     
13. 학습을 시켜서 model을 구한다. 

14. 새로운 sent = '백두산의 실제 높이가?' 등의 쿼리가 들어왔을 때
     - '백두산'에 해당하는 triple만 전처리로 필터링
     - vector v, t로 변환하고 CNN에 입력해서 output probability를 계산
     - 미리 필터링된 triple은 몇개 안될 수 있으므로 빠른 계산이 가능하다. 

15. 어쨌거나 '백두산의 높이는 얼마인가요?'가 (백두산, 높이, 2750m)와 대응한다는 
    학습데이터를 구성하는 문제가 가장 크다. 
    
``` 

- 대략 설명했지만, token을 context와 word embedding을 포함한 vector로 표현한 다음, CNN이나 RNN을 사용해서 문제를 해결하는 테크닉이 NLP에서 자주 사용되고 있습니다. 

- 이걸 서비스화 시키거나 모듈화 시키는 것은 또 다른 문제이긴 하지만....  