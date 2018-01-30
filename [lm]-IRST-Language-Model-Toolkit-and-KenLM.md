### References
  - IRST LM
    - [source](http://sourceforge.net/projects/irstlm/)
    - [paper](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&ved=0CC4QFjAC&url=https%3A%2F%2Fhermessvn.fbk.eu%2Fsvn%2Fhermes%2Fopen%2Ffederico%2Fpapers%2Finterspeech08-federico.pdf&ei=yU5pVPmfDMeUuATd6oDoAg&usg=AFQjCNEzJtJF-9rMuAOXDzZeD7LqQm2_Iw&sig2=qReGYX_JUvQBjpcE_yR1nw&bvm=bv.79142246,d.c2E&cad=rjt)
    - [presentation](http://lium3.univ-lemans.fr/mtmarathon2010/lectures/04-irstlm.pdf)
  - Ken LM
    - [site](https://kheafield.com/code/kenlm/)
    - [source](https://github.com/kpu/kenlm)
    - [paper](http://www.kheafield.com/professional/avenue/kenlm.pdf)
  - [Other LMs, p232~](http://www.statmt.org/moses/manual/manual.pdf)
    - RandLM 등의 사용법을 볼 수 있음
  - etc
    - [LM and hadoop](http://blog.naver.com/PostView.nhn?blogId=wisereign&logNo=30177611181&beginTime=0&jumpingVid=&from=search&redirect=Log&widgetTypeCall=true)

### Build language model with IRSTLM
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
* gunzip으로 iarpa_lm.gz을 풀면 아래와 같이 iARPA 포맷이다.(사이즈는 3~4배 커짐)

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
# IRST LM에서 사용하는 형태로 변환
/usr/local/irstlm/bin/compile-lm iarpa_lm.gz irst_lm

# KenLM에서 사용하는 형태로 변환
/usr/local/irstlm/bin/compile-lm --text=yes iarpa_lm arpa_lm
```
  - quantize LM
```bash
/usr/local/irstlm/bin/quantize-lm iarpa_lm.gz qarpa_lm
```

### Code
  - [env.sh](https://github.com/dsindex/blog/blob/master/env.sh)
  - [build_lm.sh](https://github.com/dsindex/blog/blob/master/build_lm.sh)

### Search language model with KenLM 
  - build binary
```bash
# IRST LM에서 생성된 ARPA 파일을 가지고 빌드한다.

KENLM=../package/kenlm/bin
${KENLM}/build_binary -s -i -w mmap arpa_lm arpa_lm.mmap
```
  - query
```bash
${KENLM}/query -s arpa_lm.mmap
대한민국
대한민국=5345 1 -4.37187	</s>=0 1 -1.42066	Total: -5.79253 OOV: 0
대한민국 정부
대한민국=5345 1 -4.37187	정부=13228 2 -2.76022	</s>=0 1 -1.60771	Total: -8.7398 OOV: 0
....
```

### Weakness of IRSTLM
  - 15G 정도 news corpus를 가지고 학습하는 경우, 아래와 같은 에러가 난다
```c++
DEBUG_LEVEL:1 dictionary size overflows code range 16777214

원인을 분석해보면 

컴파일 시 'MYCODESIZE=3'으로 컴파일되고

Makefile.am:AM_CXXFLAGS = -isystem/usr/include -W -Wall -ffor-scope -D_FILE_OFFSET_BITS=64 -D_LARGE_FILES $(BOOST_CPPFLAGS) -DMYCODESIZE=3

ngramtable.h에서 DEFCODESIZE가 3으로 설정된 다음

#ifdef MYCODESIZE
#define DEFCODESIZE  MYCODESIZE
#else
#define DEFCODESIZE  (int)2
#endif

tabletype(TABLETYPE tt,int codesize=DEFCODESIZE);

여기서 CODESIZE에 3이 할당된다. 

그런데, ngramtable.cpp에서 

code_range[3]=16777214;

이런 값이 최대 code range로 들어가 있으니, 

bool ngramtable::check_dictsize_bound()
{
  if (dict->size() >= code_range[CODESIZE]) {
        std::stringstream ss_msg;
        ss_msg << "dictionary size overflows code range " << code_range[CODESIZE];
        exit_error(IRSTLM_ERROR_MODEL, ss_msg.str());
  }
  return true;
}

여기서 중지되는 것이다.

따라서, 
ngramtable.cpp
여기에서 해당하는 값을 늘려서, 별 문제없이 돌아가는 지 테스트해본다.

    code_range[1]=255;
    code_range[2]=65535;
//  code_range[3]=16777214;
    code_range[3]=2147483640;        //increase limit for codesize 3
    code_range[4]=2147483640;
    code_range[6]=140737488360000LL; //stay below true limit
//  code_range[6]=281474977000000LL; //stay below true limit 


만약 compile-lm에서 아래와 같은 오류가 발생한다면, 

loadtxt_ram()
1-grams: reading 12806397 entries
..done level 1
2-grams: reading 32098299 entries
......done level 2
done
OOV code is 12806396
OOV code is 12806396
OOV code is 12806396
compile-lm: lmtable.h:247: virtual double irstlm::lmtable::setlogOOVpenalty(int): Assertion `dub > dict->size()' failed.

compile-lm --dub=100000000
이렇게 dictionary upper bound를 늘려서 실행시키자. 

하지만, 아래와 같은 오류가 발생하면 더이상 처리 방법이 안보인다. -_-

iarpa_lm arpa_lm
inpfile: iarpa_lm
outfile: arpa_lm
loading up to the LM level 1000 (if any)
dub: 100000000
Language Model Type of iarpa_lm is 1
Language Model Type is 1
iARPA
loadtxt_ram()
1-grams: reading 20149267 entries
....done level 1
2-grams: reading 51265493 entries
..........done level 2
compile-lm: lmtable.cpp:950: void irstlm::lmtable::checkbounds(int): Assertion `newend<=cursize[level+1]' failed.



```
  - 쿼리 데이터와 같이 '빈도수'가 부착된 데이터에 대해서 LM 빌드할 경우
```c++
입력 포맷을 바꾸고, 이에 맞춰서 코드도 수정하면 가능하다.

1. 입력 포맷
tokens = tokens + ['</s>']
print ' '.join([token + '|' + freq for token in tokens])

2. 수정 코드(irstlm-5.80.06/trunk/src/n_gram.cpp)
/*
 * input file format
 * : query tab freq
 */
istream& operator>> ( istream& fi , ngram& ng)
{
  char       w[MAX_WORD];
  long long  ifreq = 0;

  memset(w,0,MAX_WORD);
  w[0]='\0';

  assert(ng.dict != NULL);

  if (!(fi >> setw(MAX_WORD) >> w))
    return fi;

  // split w by '|' -> w, freq
  char  buf[MAX_WORD];
  char* token;
  char* save;
  const char* delim = "|";
  strcpy(buf, w);
  token = strtok_r(buf, delim, &save);
  if (token == NULL) return fi;
  strcpy(w, token);
  token = strtok_r(NULL, delim, &save);
  if (token == NULL) return fi;
  ifreq = atoi(token);

  if (strlen(w)==(MAX_WORD-1))
    cerr << "ngram: a too long word was read ("
        << w << ")\n";

  ng.pushw(w);

  if ( ifreq <= 1 ) ng.freq = 1;
  else ng.freq = ifreq;

  return fi;

}

3. LM 계산
...
# 사전을 만들기 위해서 빈도수 정보는 제거
${python} ${CDIR}/strip_freq.py < ${_INPUT} > ${_INPUT}.key
${IRSTLM}/bin/dict -InputFile=${_INPUT}.key -OutputFile=${DICT} -Freq=yes -sort=no
${IRSTLM}/bin/split-dict.pl --input ${DICT} --output ${DICT}. --parts ${SPLIT}
for subdict in `ls ${DICT}.*`
do
    filename=$(basename "$subdict")
    extension="${filename##*.}"
    ${IRSTLM}/bin/ngt -InputFile=${_INPUT} -FilterDict=${filename} -NgramSize=${NGRAM_SIZE} -OutputFile=${NGRAM}.${extension} -OutputGoogleFormat=yes &
done
...

```
  - '\<unk\>'에 대한 unigram score가 지나치게 큰 문제가 있다.
```bash
- arpa_lm 파일을 읽어서 '<unk>'에 해당하는 unigram 데이터를 찾고
- '-10' 정도의 작은 값으로 수정해준다. 
- 이렇게 하면 unknown이 섞여있는 ngram에 대한 lm score가 지나치게 높아지는 문제를 막을 수 있다. 
```
  - [language models](http://www.umiacs.umd.edu/~jbg/teaching/INFM_718_2011/lecture_6.pdf)에서 map-reduce를 사용(with stupid back-off)하는 방법이 설명되어 있는데, 데이터의 규모가 커지면 복잡한 방법보다는 심플한 방법이 더 효율적이라는 결론. 따라서, 대용량 corpus로부터 LM을 학습할때는 MR을 이용한 직접 구현을 추천

### Perplexity
  - [perplexity](https://en.wikipedia.org/wiki/Perplexity)
    - perplexity of p(probability distribution itself)
    - perplexity of q(a model)
  - [cross entropy](https://en.wikipedia.org/wiki/Cross_entropy)