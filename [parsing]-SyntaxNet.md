- [SyntaxNet](https://github.com/tensorflow/models/tree/master/syntaxnet)
- build and test
```
$ bazel test syntaxnet/... util/utf8/...
$ echo 'Simply pass one sentence per line of text into the script' | syntaxnet/demo.sh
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