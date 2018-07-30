- [Wapiti alternative](https://github.com/dsindex/Wapiti)
    - combine [Wapiti](https://github.com/Jekub/Wapiti), [Wapiti Python wrapper](https://github.com/adsva/python-wapiti) and [CQDB](https://github.com/ninjin/cqdb)
    - process line by line not file
    - use CQDB for fast lookup feature string to id(label mode only)

- about Wapiti
  - it can retrain a pretrained model.
  - it implements f(y_t, y_t-1, obs_t) bigram features.
    - [refer](https://github.com/scrapinghub/python-crfsuite/issues/41)
    - but, if the number of labels is much larger, out of memory error might be issue.
  - in case, the training data is huge and you are using ‘B’ bigram feature, then training would be failed.
    - [refer](https://github.com/Jekub/Wapiti/issues/17)
    - try to set ‘-maxiter 100’ manually
    