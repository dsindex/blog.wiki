- [fastText](https://github.com/facebookresearch/fastText)
- paper
  - [Enriching Word Vectors with Subword Information](https://arxiv.org/pdf/1607.04606v1.pdf)
  ```
  - originally same as word2vec
  - using subword(3-5 character n-gram of a word) feature via bucket
  ```
  - [Bag of Tricks for Efficient Text Classification](https://arxiv.org/pdf/1607.01759v2.pdf)
  ```
  - similar architecture like CBOW model
  - 'Bag of Tricks' for n-gram features via bucket
  - hierarchical softmax for very large output classes 
  ```
- training word vector
```shell
# i trained word vectors with a huge news corpus(Korean text, 138G)
$ ./fasttext skipgram -input ${DATADIR}/news-huge.txt -output ${RESULTDIR}/news-huge -lr 0.025 -dim 100 \
       -ws 5 -epoch 1 -minCount 5 -neg 5 -loss ns -bucket 2000000 \
       -minn 3 -maxn 6 -thread 16 -verbose 1000 -t 1e-4

```
- classification results
```shell
$ ./classification-results.sh
...
Working on dataset ag_news
P@1: 0.924
Number of examples: 7600
Working on dataset sogou_news
P@1: 0.967
Number of examples: 60000
Working on dataset dbpedia
P@1: 0.986
Number of examples: 70000
Working on dataset yelp_review_polarity
P@1: 0.956
Number of examples: 38000
Working on dataset yelp_review_full
P@1: 0.639
Number of examples: 50000
Working on dataset yahoo_answers
P@1: 0.723
Number of examples: 60000
Working on dataset amazon_review_full
P@1: 0.602
Number of examples: 650000
Working on dataset amazon_review_polarity
P@1: 0.946
Number of examples: 400000

$ cat data/amazon_review_polarity.test | more
...
__label__2 , fantastic book , i ' ll read anything lansdale writes ...
...
__label__1 , don ' t buy it ! , i owned this product for only 3 months and ...
...
__label__2 , good stuff , i ' m getting buff as i type ...
...
__label__1 , bad trimmer and service , i bought this trimmer 12/20/07 ...
...
```
- [python interface fastText.py](https://github.com/salestock/fastText.py)
- [test code for fastText.py](https://github.com/dsindex/pyfastText)