### references
  - IRST LM
    - [source](http://sourceforge.net/projects/irstlm/)
    - [paper](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&ved=0CC4QFjAC&url=https%3A%2F%2Fhermessvn.fbk.eu%2Fsvn%2Fhermes%2Fopen%2Ffederico%2Fpapers%2Finterspeech08-federico.pdf&ei=yU5pVPmfDMeUuATd6oDoAg&usg=AFQjCNEzJtJF-9rMuAOXDzZeD7LqQm2_Iw&sig2=qReGYX_JUvQBjpcE_yR1nw&bvm=bv.79142246,d.c2E&cad=rjt)
    - [presentation](http://lium3.univ-lemans.fr/mtmarathon2010/lectures/04-irstlm.pdf)
  - Ken LM
    - [site](https://kheafield.com/code/kenlm/)
    - [source](https://github.com/kpu/kenlm)
    - [paper](http://www.kheafield.com/professional/avenue/kenlm.pdf)

### build language model with IRSTLM
  - prepare corpus
```
doc.txt

* hdfs를 사용하면 여러 서버에서 접근이 용이해진다.
* corpus를 전처리해서, 불필요한 토큰은 삭제하거나 태그로 치환하면 사이즈를 줄일 수 있다.
  ** application에 따라 다르게 처리
```
  - make dictionary
```bash
/usr/local/irstlm/bin/dict -InputFile=../doc.txt -OutputFile=dict -Freq=yes -sort=no

* 최초 dictionary는 master server에서 생성
```
  - split dictionary
```bash
/usr/local/irstlm/bin/split-dict.pl --input dict --output dict. --parts 3

* 사용 가능한 process(or server)의 수만큼 사전을 쪼갠다.
```
  - generate ngram (distributable)
```bash
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.000 -NgramSize=3 -OutputFile=ngram.000 -OutputGoogleFormat=yes
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.001 -NgramSize=3 -OutputFile=ngram.001 -OutputGoogleFormat=yes
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.002 -NgramSize=3 -OutputFile=ngram.002 -OutputGoogleFormat=yes

* 개별 process에 job을 할당시킨다.
```
  - estimate single LMs (distributable)
```bash
/usr/local/irstlm/bin/build-sublm.pl --size 3 --ngrams ngram.000 --sublm lm.000
/usr/local/irstlm/bin/build-sublm.pl --size 3 --ngrams ngram.001 --sublm lm.001
/usr/local/irstlm/bin/build-sublm.pl --size 3 --ngrams ngram.002 --sublm lm.002

* 개별 process에 job을 할당시킨다.
```
  - merge single LMs
```
/usr/local/irstlm/bin/merge-sublm.pl --size 3 --sublm lm -lm iarpa_lm.gz

* 개별 process가 생성한 lm들을 한 server에 모으고, 병합한다.
* gunzip으로 iarpa_lm.gz을 풀면 아래와 같이 ARPA 포맷이다.(사이즈는 3~4배 커짐)

iARPA

\data\
ngram 1= 2175543
ngram 2= 7844101
ngram 3= 10286822

\1-grams:
-6.965161 평화로추돌사고 -0.301030
-6.965161 근교호텔 -0.301030
...

```
  - transform arpa format to irstlm format
```bash
/usr/local/irstlm/bin/compile-lm iarpa_lm.gz irstlm.lm

* ARPA는 일반적인 ngram 데이터 포맷이므로, 다른 toolkit에서 사용 가능하다.
* IRST LM에서 사용하는 형태로 변환
```
  - quantize LM
```bash
/usr/local/irstlm/bin/quantize-lm iarpa_lm.gz qarpa_lm

* qarpa_lm은 ARPA 포맷인데, 사이즈가 대폭줄어든 형태
* kenlm 등에서 사용할때, quantized lm을 쓰도록 하자.
```
  - bash script
```bash
#!/bin/bash

set -o errexit

export LC_ALL=ko_KR.UTF-8
export LANG=ko_KR.UTF-8

# directory
## current dir of this script
CDIR=$(readlink -f $(dirname $(readlink -f ${BASH_SOURCE[0]})))
PDIR=$(readlink -f $(dirname $(readlink -f ${BASH_SOURCE[0]}))/..)

IRSTLM=/usr/local/irstlm/bin
DOC=../doc.txt
DICT=${CDIR}/dict
NGRAM=${CDIR}/ngram
LM=${CDIR}/lm
ARPA=${CDIR}/iarpa_lm.gz
QARPA=${CDIR}/qarpa_lm
SPLIT=3
NGRAM_SIZE=3

${IRSTLM}/dict -InputFile=${DOC} -OutputFile=${DICT} -Freq=yes -sort=no
${IRSTLM}/split-dict.pl --input ${DICT} --output ${DICT}. --parts ${SPLIT}
for subdict in `ls ${DICT}.*`
do
    filename=$(basename "$subdict")
    extension="${filename##*.}"
    ${IRSTLM}/ngt -InputFile=${DOC} -FilterDict=${filename} -NgramSize=${NGRAM_SIZE} -OutputFile=${NGRAM}.${extension} -OutputGoogleFormat=yes
done

for subngram in `ls ${NGRAM}.*`
do
    filename=$(basename "$subngram")
    extension="${filename##*.}"
    ${IRSTLM}/build-sublm.pl --size ${NGRAM_SIZE} --ngrams ${subngram} --sublm ${LM}.${extension}
done

${IRSTLM}/merge-sublm.pl --size ${SPLIT} --sublm ${LM} -lm ${ARPA}
${IRSTLM}/quantize-lm ${ARPA} ${QARPA}

```

### search language model with KenLM

  - build binary
```bash
KENLM=../package/kenlm/bin

${KENLM}/build_binary -s -w mmap ../irstlm/qarpa_lm qarpa_lm.mmap
```