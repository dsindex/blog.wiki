- [SyntaxNet](https://github.com/tensorflow/models/tree/master/syntaxnet)
- build and test
```
$ bazel test syntaxnet/... util/utf8/...
$ echo 'Simply pass one sentence per line of text into the script' | syntaxnet/demo.sh

1	Simply	_	ADV	RB	_	0		_	_
2	pass	_	VERB	VB	_	0		_	_
3	one	_	NUM	CD	_	0		_	_
4	sentence	_	NOUN	NN	_	0		_	_
5	per	_	ADP	IN	_	0		_	_
6	line	_	NOUN	NN	_	0		_	_
7	of	_	ADP	IN	_	0		_	_
8	text	_	NOUN	NN	_	0		_	_
9	into	_	ADP	IN	_	0		_	_
10	the	_	DET	DT	_	0		_	_
11	script	_	NOUN	NN	_	0		_	_


1	Simply	_	ADV	RB	_	2	advmod	_	_
2	pass	_	VERB	VB	_	0	ROOT	_	_
3	one	_	NUM	CD	_	4	num	_	_
4	sentence	_	NOUN	NN	_	2	dobj	_	_
5	per	_	ADP	IN	_	4	prep	_	_
6	line	_	NOUN	NN	_	5	pobj	_	_
7	of	_	ADP	IN	_	6	prep	_	_
8	text	_	NOUN	NN	_	7	pobj	_	_
9	into	_	ADP	IN	_	2	prep	_	_
10	the	_	DET	DT	_	11	det	_	_
11	script	_	NOUN	NN	_	9	pobj	_	_


Input: Simply pass one sentence per line of text into the script
Parse:
pass VB ROOT
 +-- Simply RB advmod
 +-- sentence NN dobj
 |   +-- one CD num
 |   +-- per IN prep
 |       +-- line NN pobj
 |           +-- of IN prep
 |               +-- text NN pobj
 +-- into IN prep
     +-- script NN pobj
         +-- the DT det
```
- train other corpus
  - detail code is [here](https://github.com/dsindex/syntaxnet)
  - train UD_English Corpus from Universal Treebank
  ```
  - evaluation accuracy is around 88%, not that high.
  ```
  - train Korean Sejong Corpus
  ```
  - convert constituent parse to dependency parse 
    and split eojeol-based token to morpheme-based to train parser.

  ; 프랑스의 세계적인 의상 디자이너 엠마누엘 웅가로가 실내 장식용 직물 디자이너로 나섰다.
  (S  (NP_SBJ (NP (NP_MOD 프랑스/NNP + 의/JKG)
                  (NP (VNP_MOD 세계/NNG + 적/XSN + 이/VCP + ᆫ/ETM)
                      (NP (NP 의상/NNG)
                          (NP 디자이너/NNG))))
              (NP_SBJ (NP 엠마누엘/NNP)
                  (NP_SBJ 웅가로/NNP + 가/JKS)))
          (VP (NP_AJT (NP (NP (NP 실내/NNG)
                          (NP 장식/NNG + 용/XSN))
                      (NP 직물/NNG))
                  (NP_AJT 디자이너/NNG + 로/JKB))
              (VP 나서/VV + 었/EP + 다/EF + ./SF)))  

  # if you want to visualize this constituent tree, 
    use https://github.com/dsindex/syntree

  1 프랑스의 프랑스/NNP + 의/JKG NP_MOD 4
  2 세계적인 세계/NNG + 적/XSN + 이/VCP + ᆫ/ETM VNP_MOD 4
  3 의상 의상/NNG NP 4
  4 디자이너 디자이너/NNG NP 6
  5 엠마누엘 엠마누엘/NNP NP 6
  6 웅가로가 웅가로/NNP + 가/JKS NP_SBJ 11
  7 실내 실내/NNG NP 8
  8 장식용 장식/NNG + 용/XSN NP 9
  9 직물 직물/NNG NP 10
  10 디자이너로 디자이너/NNG + 로/JKB NP_AJT 11
  11 나섰다. 나서/VV + 었/EP + 다/EF + ./SF VP 0

  1 프랑스 프랑스 NNP NNP _ 2 MOD _ _
  2 의 의 JKG JKG _ 8 NP_MOD _ _
  3 세계 세계 NNG NNG _ 4 MOD _ _
  4 적 적 XSN XSN _ 5 MOD _ _
  5 이 이 VCP VCP _ 6 MOD _ _
  6 ᆫ ᆫ ETM ETM _ 8 VNP_MOD _ _
  7 의상 의상 NNG NNG _ 8 NP _ _
  8 디자이너 디자이너 NNG NNG _ 10 NP _ _
  9 엠마누엘 엠마누엘 NNP NNP _ 10 NP _ _
  10 웅가로 웅가로 NNP NNP _ 11 MOD _ _
  11 가 가 JKS JKS _ 18 NP_SBJ _ _
  12 실내 실내 NNG NNG _ 13 NP _ _
  13 장식 장식 NNG NNG _ 14 MOD _ _
  14 용 용 XSN XSN _ 15 NP _ _
  15 직물 직물 NNG NNG _ 16 NP _ _
  16 디자이너 디자이너 NNG NNG _ 17 MOD _ _
  17 로 로 JKB JKB _ 18 NP_AJT _ _
  18 나서 나서 VV VV _ 19 MOD _ _
  19 었 었 EP EP _ 20 MOD _ _
  20 다 다 EF EF _ 21 MOD _ _
  21 . . SF SF _ 0 VP _ _
  
  - evaluation accuracy(UAS) is over 94% with structured model.
    ...
    INFO:tensorflow:Seconds elapsed in evaluation: 116.51, eval metric: 94.07%
    ...
    to the best of my knowledge,
    Korean dependency parsing accuracy(eoj-based) of state of arts is around 91%.
    in this case, however, there should be label bias on computing accuracy 
    because i add 'MOD' label to inter-eojeol relations
    (adjacent morphemes in the same eojeol).
    for fair comparison, 
    we need to convert morpheme-based parse to eoj-based parse before computing accuracy. 
    ...
    accuracy(UAS) = 0.882807
    ...
    i think this result is worse than CRF-ME based parser which i developed 5 months ago.  
    -_-;;
    some kinds of tuning are heavily demanding.
  ```