### references
  - IRST LM
    - [source](http://sourceforge.net/projects/irstlm/)
    - [paper](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&ved=0CC4QFjAC&url=https%3A%2F%2Fhermessvn.fbk.eu%2Fsvn%2Fhermes%2Fopen%2Ffederico%2Fpapers%2Finterspeech08-federico.pdf&ei=yU5pVPmfDMeUuATd6oDoAg&usg=AFQjCNEzJtJF-9rMuAOXDzZeD7LqQm2_Iw&sig2=qReGYX_JUvQBjpcE_yR1nw&bvm=bv.79142246,d.c2E&cad=rjt)
    - [presentation](http://lium3.univ-lemans.fr/mtmarathon2010/lectures/04-irstlm.pdf)
  - Ken LM
    - [site](https://kheafield.com/code/kenlm/)
    - [source](https://github.com/kpu/kenlm)
    - [paper](http://www.kheafield.com/professional/avenue/kenlm.pdf)

### build language model in distributed context
  - prepare corpus
```
doc.txt

* hdfs를 사용하면 여러 서버에서 접근이 용이해진다.
```
  - make dictionary
```
/usr/local/irstlm/bin/dict -InputFile=../doc.txt -OutputFile=dict -Freq=yes -sort=no

* 최초 dictionary는 master server에서 생성
```
  - split dictionary
```
/usr/local/irstlm/bin/split-dict.pl --input dict --output dict. --parts 3

* 사용 가능한 process(or server)의 수만큼 사전을 쪼갠다.
```
  - generate ngram (distributable)
```
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.000 -NgramSize=3 -OutputFile=ngram.000 -OutputGoogleFormat=yes
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.001 -NgramSize=3 -OutputFile=ngram.001 -OutputGoogleFormat=yes
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.002 -NgramSize=3 -OutputFile=ngram.002 -OutputGoogleFormat=yes

* 개별 process에 job을 할당시킨다.
```
  - estimate single LMs (distributable)
```
/usr/local/irstlm/bin/build-sublm.pl --size 3 --ngrams ngram.000 --sublm lm.000
/usr/local/irstlm/bin/build-sublm.pl --size 3 --ngrams ngram.001 --sublm lm.001
/usr/local/irstlm/bin/build-sublm.pl --size 3 --ngrams ngram.002 --sublm lm.002

* 개별 process에 job을 할당시킨다.
```
  - merge single LMs
```
/usr/local/irstlm/bin/merge-sublm.pl --size 3 --sublm lm -lm iarpa_lm.gz

* 개별 process가 생성한 lm들을 한 server에 모으고, 병합한다.
```
