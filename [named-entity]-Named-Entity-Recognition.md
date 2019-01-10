### Named Entity Recognition

- Guide Implementation
  - [etagger](https://github.com/dsindex/etagger)

- Algorithms & Implementation
  - [NLP Progress(NER)](https://github.com/sebastianruder/NLP-progress/blob/master/english/named_entity_recognition.md)
  - CRF
    - implementation
      - [CRF++](http://taku910.github.io/crfpp/)
      - [CRFSuite](http://www.chokkan.org/software/crfsuite/)
      - [Wapiti](https://github.com/dsindex/Wapiti)
        - [ner2016 in Korean](https://github.com/dsindex/Wapiti/blob/master/ner2016/REAME.md)
  - CRF with word embedding
    - implementation
      - [maxent-ner-tagger with word embedding](https://github.com/melanietosik/maxent-ner-tagger/blob/master/README.md)
        - 90.2% for CoNLL 2003 shared task
      - [deep-crf](https://github.com/aonotas/deep-crf/blob/master/README.md)
    - references
      - [Revisiting Embedding Features for Simple Semi-supervised Learning](http://ir.hit.edu.cn/~jguo/papers/emnlp2014-semiemb.pdf)
  - LSTM / LSTM-CNN
    - implementation
      - [ner-lstm(tensorflow)](https://github.com/monikkinom/ner-lstm)
      - [Named-Entity-Recognition-Bidirectional-LSTM-CNNs](https://github.com/kamalkraj/Named-Entity-Recognition-with-Bidirectional-LSTM-CNNs)
    - references
      - [Named Entity Recognition with Bidirectional LSTM-CNNs](https://www.aclweb.org/anthology/Q16-1026)
      - [Natural Language Processing (Almost) from Scratch](http://www.jmlr.org/papers/volume12/collobert11a/collobert11a.pdf)
  - LSTM-CRF
    - implementation
      - [tagger(theano)](https://github.com/glample/tagger/blob/master/README.md)
      - [NeuroNER(tensorflow, python3.5)](https://github.com/Franck-Dernoncourt/NeuroNER)
      - [sequence_tagging(tensorflow)](https://github.com/guillaumegenthial/sequence_tagging)
        - recommended
      - [tf_ner](https://github.com/guillaumegenthial/tf_ner)
    - references
      - [LSTM-CRF models for named entity recognition](https://www.jstage.jst.go.jp/article/transinf/E100.D/4/E100.D_2016EDP7179/_pdf)
      - [RECURRENT CONDITIONAL RANDOM FIELD FOR LANGUAGE UNDERSTANDING](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/rcrf_v9-1.pdf)
      - [Neural Architectures for Named Entity Recognition](https://arxiv.org/pdf/1603.01360v3.pdf)
      - [Bidirectional LSTM-CRF Models for Sequence Tagging](https://pdfs.semanticscholar.org/af88/ce6116c2cd2927a4198745e99e5465173783.pdf)
      - [Automatic Korean Word Spacing using Deep Learning](http://www.eiric.or.kr/util/pdsFileDownload.php?db=TB_PostConference2&fileName=FN_1606287095396.pdf&seq=5321)
      - [End-to-end Sequence Labeling via Bi-directional LSTM-CNNs-CRF](https://arxiv.org/pdf/1603.01354.pdf)    
      - [rnn with crf and tensorflow](https://guillaumegenthial.github.io/sequence-tagging-with-tensorflow.html)
  - LSTM-Attention
    - implementation
      - [NFGEC](https://github.com/shimaokasonse/NFGEC)
    - references
      - [Neural Architectures for Fine-grained Entity Type Classification](https://arxiv.org/pdf/1606.01341.pdf)
        - images
        ![ner_attention](https://raw.githubusercontent.com/dsindex/blog/master/images/ner_attention.jpg)
        ![ner_attention_math1](https://raw.githubusercontent.com/dsindex/blog/master/images/ner_attention_math1.jpg)
        ![ner_attention_math2](https://raw.githubusercontent.com/dsindex/blog/master/images/ner_attention_math2.jpg)
      - [A STRUCTURED SELF-ATTENTIVE SENTENCE EMBEDDING](https://arxiv.org/pdf/1703.03130.pdf)
        - images
        ![multi_head_self_attention](https://raw.githubusercontent.com/dsindex/blog/master/images/mult_head_self_attention.png)
      - [attentive sequence model(using self-attention)](https://arxiv.org/pdf/1801.00625.pdf)
        - images
        ![self-attention](https://raw.githubusercontent.com/dsindex/blog/master/images/self-attention.png)
        ![self-attention-map](https://raw.githubusercontent.com/dsindex/blog/master/images/self-attention-map.png)
  - Transformer
    - implementation
      - [torchnlp](https://github.com/kolloldas/torchnlp) 
  - with LM embedding
    - references
      - [Semi-supervised sequence tagging with bidirectional language models](https://arxiv.org/pdf/1705.00108.pdf)
      - [Deep contextualized word representations](https://arxiv.org/pdf/1802.05365.pdf)
      - [Semi-Supervised Sequence Modeling with Cross-View Training](https://arxiv.org/pdf/1809.08370.pdf)
      - [Contextual String Embeddings for Sequence Labeling](http://alanakbik.github.io/papers/coling2018.pdf)

- Evaluation
  - [Named-Entity evaluation metrics based on entity-level](http://www.davidsbatista.net/blog/2018/05/09/Named_Entity_Evaluation/)

- Reproducibility
  - [reproducibility study on neural ner](http://science-miner.com/a-reproducibility-study-on-neural-ner/)

- Hyper-parameters Tuning
  - [Optimal Hyper-parameters for Deep LSTM-Networks for Sequence Labeling Tasks](https://arxiv.org/pdf/1707.06799.pdf)
    - Tagging schemes
```
    Tagging schemes. While the POS task assigns a syntactic role for each word in a sentence, the remaining
four tasks associate labels for segments in a sentence. This is achieved by using a special tagging scheme
to identify the segment boundaries. We evaluate the BIO, IOB, and IOBES schemes. The BIO scheme
marks the beginning of a segment with a B- tag and all other tokens of the same span with a I- tag.
The O tag is used to tokens that are outside of a segment. The IOB scheme is similar to the BIO scheme,
however, here the tag B- is only used to start a segment if the previous token is of the same class but
is not part of the segment. The chunking data from CoNLL 2000 is provided using the BIO-scheme,
while the NER dataset from CoNLL 2003 has an IOB tagging scheme. The IOBES scheme distinguishes
between single token segments, which are tagged with an S- tag, the beginning of a segment that is
tagged with a B- tag, the last token of a segment which is tagged with an E- tag, and tokens inside
a segment which are tagged with an I- tag. It is unclear which tagging scheme is in general better.
Collobert et al. (2011) decided to use the most expressive IOBES tagging scheme for all their tasks. The
results of our evaluations can be found in section 7.5.

     * BIO tagging scheme is equal to IOB2
```