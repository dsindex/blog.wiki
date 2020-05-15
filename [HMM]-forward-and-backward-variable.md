### forward(alpha), backward(beta) variable

[`Hidden Markov Model`](http://blog.daum.net/hazzling/15669927)에서 관측열의 확률 P(O)를 계산할때 사용하는  `forward variable`, `backward variable`에 대해서 수식 전개를 하면 아래와 같다. (더 자세한 사항은 [Linguist's Guide to Statistics](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.48.3847) 참고)

![alpha_beta](https://raw.githubusercontent.com/dsindex/blog/master/images/alpha_beta.png)

P(O)를 계산할때는 굳이 beta값은 필요가 없을것이다. 그렇다면, 모델을 학습시킬 때는 beta값이 어떤 역할을 하는지 수식을 전개시켜서 확인해보자.   우선 transition probability를 추정하기 위해서 "어떤 특정 관측열 O가 주어졌을 때, 시간 t의 상태가  si이고  시간 t+1의 상태가 sj일 확율"을 계산할 필요가 있다. 그래야 전체 관측열 데이터를 가지고 통계적으로 추정할 수 있을 것이니...   
이 확률값을 epsilon(t, i, j)이라고 전개하면 아래와 같다.   

![forward_backward_var](https://raw.githubusercontent.com/dsindex/blog/master/images/forward_backward_var.png)

epsilon 값은 alpha, beta 값을 포함하기 때문에 `forward-backward variable`이라고 부르며 beta 값이 없으면 이것을 계산할수가 없을 것이다.

구체적인 예시를 들어 설명한 [이 글](https://operatingsystems.tistory.com/m/entry/Data-Mining-ForwardBackward-algorithm)과 [이 글](https://operatingsystems.tistory.com/m/entry/Data-Mining-HMM-Forward-algorithm-and-Viterbi-algorithm?category=624326)을 읽어보면 많은 도움이 될 것 같다.


### posterior decoding

sequence labeling에서 개별 label의 score를 얻어내는 decoding 기법.
[wapiti crf tool](https://wapiti.limsi.fr/manual.html) 참고.
```
-p | --post
Use posterior decoding instead of the classical  Viterbi  decoding. This generally produce better results at the cost of slower decoding.  This  also  allow  to  output normalized  score  for sequences and labels.
```
- 1) alpha, beta variable 계산하고 time=t에서 state=j일 확률을 alpha, beta를 이용해서 계산
  - [tag_postsc()](https://github.com/Jekub/Wapiti/blob/master/src/decoder.c#L154)
- 2) tag_viterbi()에서 viterbi decoding한 결과로 most likely state sequence
  - [tag_viterbi()](https://github.com/Jekub/Wapiti/blob/master/src/decoder.c#L228)
- 3) 개별 time=t에서 prediction한 결과 state=j에 대한 확률은 1)에서 계산해둔 결과를 참조