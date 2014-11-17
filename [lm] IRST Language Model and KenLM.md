### references
  - [source](http://sourceforge.net/projects/irstlm/)
  - [paper](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&ved=0CC4QFjAC&url=https%3A%2F%2Fhermessvn.fbk.eu%2Fsvn%2Fhermes%2Fopen%2Ffederico%2Fpapers%2Finterspeech08-federico.pdf&ei=yU5pVPmfDMeUuATd6oDoAg&usg=AFQjCNEzJtJF-9rMuAOXDzZeD7LqQm2_Iw&sig2=qReGYX_JUvQBjpcE_yR1nw&bvm=bv.79142246,d.c2E&cad=rjt)
  - [presentation](http://lium3.univ-lemans.fr/mtmarathon2010/lectures/04-irstlm.pdf)

### build lm
  - prepare corpus
```
doc.txt
```
  - make dictionary
```
/usr/local/irstlm/bin/dict -InputFile=../doc.txt -OutputFile=dict.txt -Freq=yes -sort=no
```
  - split dictionary
```
/usr/local/irstlm/bin/split-dict.pl --input dict.txt --output dict.txt. --parts 3
```
