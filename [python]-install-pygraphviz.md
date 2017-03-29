- OS X
```
$ brew install graphviz
* depending on your version : /usr/local/Cellar/graphviz/2.40.1/include/graphviz
$ pip install pygraphviz --install-option="--include-path=/usr/local/Cellar/graphviz/2.40.1/include/graphviz" --install-option="--library-path=/usr/local/lib/graphviz/" --user
```

- CentOS 7
```
$ sudo yum install graphviz.x86_64 graphviz-devel.x86_64
$ pip install pygraphviz --install-option="--include-path=/usr/include/graphviz" --install-option="--library-path=/usr/lib64/graphviz/" --user
```