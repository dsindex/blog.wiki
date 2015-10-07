- [Wapiti](https://wapiti.limsi.fr/manual.html)
- how to
```
git clone https://github.com/Jekub/Wapiti.git
cd Wapiti
make
./wapiti --help

[train]
./wapiti train -p dat/nppattern.txt dat/nptrain.txt npmodel

[label]
./wapiti label -m npmodel -s dat/nptest.txt nptest.txt.out

```
- [python wrapper](https://github.com/adsva/python-wapiti)