### Named Entity Recognition

- Algorithms & Implementation
  - CRF
    - implementation
      - [CRF++](http://taku910.github.io/crfpp/)
      - [Wapiti](https://github.com/dsindex/Wapiti)
        - [ner2016 in Korean](https://github.com/dsindex/Wapiti/blob/master/ner2016/REAME.md)
  - LSTM
    - implementation
      - [ner-lstm(tensorflow)](https://github.com/monikkinom/ner-lstm)
  - LSTM-CRF
    - implementation
      - [tagger(theano)](https://github.com/glample/tagger/blob/master/README.md)
      - [NeuroNER(tensorflow, python3.5)](https://github.com/Franck-Dernoncourt/NeuroNER)
    - references
      - [RECURRENT CONDITIONAL RANDOM FIELD FOR LANGUAGE UNDERSTANDING](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/rcrf_v9-1.pdf)
      - [Neural Architectures for Named Entity Recognition](https://arxiv.org/pdf/1603.01360v3.pdf)
      ![lstm-crf-1](https://raw.githubusercontent.com/dsindex/blog/master/images/lstm-crf-1.jpeg)
      ![lstm-crf-2](https://raw.githubusercontent.com/dsindex/blog/master/images/lstm-crf-2.jpeg)
      - [Bidirectional LSTM-CRF Models for Sequence Tagging](https://pdfs.semanticscholar.org/af88/ce6116c2cd2927a4198745e99e5465173783.pdf)
      - [Automatic Korean Word Spacing using Deep Learning](http://www.eiric.or.kr/util/pdsFileDownload.php?db=TB_PostConference2&fileName=FN_1606287095396.pdf&seq=5321)
      - [End-to-end Sequence Labeling via Bi-directional LSTM-CNNs-CRF](https://arxiv.org/pdf/1603.01354.pdf)    
  - biLSTM-Attention
    - implementation
      - [NFGEC](https://github.com/shimaokasonse/NFGEC)
    - references
      - [Neural Architectures for Fine-grained Entity Type Classification](https://arxiv.org/pdf/1606.01341.pdf)
      ![ner_attention](https://raw.githubusercontent.com/dsindex/blog/master/images/ner_attention.jpg)
      ![ner_attention_math1](https://raw.githubusercontent.com/dsindex/blog/master/images/ner_attention_math1.jpg)
      ![ner_attention_math2](https://raw.githubusercontent.com/dsindex/blog/master/images/ner_attention_math2.jpg)
      - [seq2seq attention mechanism](https://talbaumel.github.io/attention/)
      ![seq2seq_attention_machanism](https://raw.githubusercontent.com/dsindex/blog/master/images/seq2seq_attention_machanism.jpg)

