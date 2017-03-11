- 간단한 샘플을 가지고 word2vec이 어떻게 학습하는 지 보여주는 visualizer
  - [web](https://ronxin.github.io/wevi/)
  - [usage](https://docs.google.com/document/d/1qUH1LvNcp5msoh2FEwTQAUX8KfMq2faGpNv4s4WXhgg/pub)
  - [git](https://github.com/ronxin/wevi)
  - [word2vec explained](http://www-personal.umich.edu/~ronxin/pdf/w2vexp.pdf)에서 우연히 발견했다.

- 입력 샘플
```
drink^juice|apple,eat^apple|orange,drink^juice|rice,drink^milk|juice,drink^rice|milk,drink^milk|water,orange^apple|juice,apple^drink|juice,rice^drink|milk,milk^water|drink,water^juice|drink,juice^water|drink
마시다^주스|사과,먹다^사과|오렌지,마시다^주스|밥,마시다^우유|주스,마시다^밥|우유,마시다^우유|물,오렌지^사과|주스,사과^마시다|주스,밥^마시다|우유,우우^물|마시다,물^주스|마시다,주스^물|마시다

king|kindom,queen|kindom,king|palace,queen|palace,king|royal,queen|royal,king|George,queen|Mary,man|rice,woman|rice,man|farmer,woman|farmer,man|house,woman|house,man|George,woman|Mary
왕|왕국,여왕|왕국,왕|왕궁,여왕|왕궁,왕|왕가,여왕|왕가,왕|조지,여왕|메리,남자|쌀,여자|쌀,남자|농부,여자|농부,남자|집,여자|집,남자|조지,여자|메리
```
![word2vec visualizer](https://raw.githubusercontent.com/dsindex/blog/master/images/wor2vec_visualizer.png)
