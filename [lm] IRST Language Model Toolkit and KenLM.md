### references
  - IRST LM
    - [source](http://sourceforge.net/projects/irstlm/)
    - [paper](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&ved=0CC4QFjAC&url=https%3A%2F%2Fhermessvn.fbk.eu%2Fsvn%2Fhermes%2Fopen%2Ffederico%2Fpapers%2Finterspeech08-federico.pdf&ei=yU5pVPmfDMeUuATd6oDoAg&usg=AFQjCNEzJtJF-9rMuAOXDzZeD7LqQm2_Iw&sig2=qReGYX_JUvQBjpcE_yR1nw&bvm=bv.79142246,d.c2E&cad=rjt)
    - [presentation](http://lium3.univ-lemans.fr/mtmarathon2010/lectures/04-irstlm.pdf)
  - Ken LM
    - [site](https://kheafield.com/code/kenlm/)
    - [source](https://github.com/kpu/kenlm)
    - [paper](http://www.kheafield.com/professional/avenue/kenlm.pdf)

### build lm
  - prepare corpus
```
doc.txt
```
  - make dictionary
```
/usr/local/irstlm/bin/dict -InputFile=../doc.txt -OutputFile=dict -Freq=yes -sort=no
```
  - split dictionary
```
/usr/local/irstlm/bin/split-dict.pl --input dict --output dict. --parts 3
```
  - generate ngram
```
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.000 -NgramSize=3 -OutputFile=ngram.000 -OutputGoogleFormat=yes
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.001 -NgramSize=3 -OutputFile=ngram.001 -OutputGoogleFormat=yes
/usr/local/irstlm/bin/ngt -InputFile=../doc.txt -FilterDict=dict.002 -NgramSize=3 -OutputFile=ngram.002 -OutputGoogleFormat=yes
```
