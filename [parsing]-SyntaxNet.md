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
  evaluation accuracy is around 88%, not that high.
  ```
  - train Korean Sejong Corpus
  ```
  i'd converted constituent parse to dependency parse. 
  and then split eojeol-based token to morpheme-based to train parser.
  surprisingly, evaluation accuracy(maybe UAS) is over 92% with greedy model.
  ...
  INFO:tensorflow:Seconds elapsed in evaluation: 14.29, eval metric: 92.96%
  ...
  to the best of my knowledge, Korean dependency parsing accuracy of state of arts is around 91%. 
  ```