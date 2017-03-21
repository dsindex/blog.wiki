### Named Entity Recognition

- Algorithms & Implementation
  - CRF
    - implementation
      - [CRF++](http://taku910.github.io/crfpp/)
      - [Wapiti](https://github.com/dsindex/Wapiti)
        - [ner2016 in Korean](https://github.com/dsindex/Wapiti/blob/master/ner2016/REAME.md)
  - Neural Networks
    - [Stanford lecutre note, Neural Networks for NER](http://nlp.stanford.edu/~socherr/pa4_ner.pdf)
  - RNN-CRF
    - intro
    ```
    rnn으로 sequence labeling(tagging) 할 때
    각 time step별로 output layer에서 softmax를
    적용해서 output tag를 구한다.
    이 때, memm처럼 label bias가 있을 수 있는데,
    이 문제를 crf와 결합해서 해결할 수 있다.
    더불어 crf처럼 predefined feature set을
    정의하지 않아도 되기 때문에 좀더 지능적이다.
    ```
    - implementation
      - [BiLSTM-CRF implementation based on theano](https://github.com/glample/tagger/blob/master/README.md)
    - references
      - [RECURRENT CONDITIONAL RANDOM FIELD FOR LANGUAGE UNDERSTANDING](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/rcrf_v9-1.pdf)
      - [Neural Architectures for Named Entity Recognition](https://arxiv.org/pdf/1603.01360v3.pdf)
      ![lstm-crf-1](https://raw.githubusercontent.com/dsindex/blog/master/images/lstm-crf-1.jpeg&)
      ![lstm-crf-2](https://raw.githubusercontent.com/dsindex/blog/master/images/lstm-crf-2.jpeg&)
      - [Bidirectional LSTM-CRF Models for Sequence Tagging](https://pdfs.semanticscholar.org/af88/ce6116c2cd2927a4198745e99e5465173783.pdf)
      - [Automatic Korean Word Spacing using Deep Learning](http://www.eiric.or.kr/util/pdsFileDownload.php?db=TB_PostConference2&fileName=FN_1606287095396.pdf&seq=5321)
      - [End-to-end Sequence Labeling via Bi-directional LSTM-CNNs-CRF](https://arxiv.org/pdf/1603.01354.pdf)    

- Acquisition of Named Entity tagged corpus
  - [Named Entity Corpus Construction using Wikipedia and DBpedia Ontology](http://www.lrec-conf.org/proceedings/lrec2014/pdf/688_Paper.pdf)
  - [Automatic Acquisition of Named Entity Tagged Corpus from World Wide](http://isoft.postech.ac.kr/publication/iconf/acl03_an.pdf)

### Wikipedia

- Korean Wikipedia
  - [dump](http://dumps.wikimedia.org/kowiki/latest/)
  - files
  ```
  kowiki-latest-abstract.xml
    : 개별 페이지들에 대한 요약 정보, 예를 들어 아래와 같이 생겼다. 
      <doc>
      <title>위키백과: 지미 카터</title>
      <url>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0</url>
      <abstract>|원래 이름 = James Earl Carter, Jr.</abstract>
      <links>
      <sublink linktype="nav"><anchor>생애</anchor> <link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EC.83.9D.EC.95.A0</link></sublink>
      <sublink linktype="nav"><anchor>정계 입문</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EC.A0.95.EA.B3.84_.EC.9E.85.EB.AC.B8</link></sublink>
      <sublink linktype="nav"><anchor>대통령 재임</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EB.8C.80.ED.86.B5.EB.A0.B9_.EC.9E.AC.EC.9E.84</link></sublink>
      <sublink linktype="nav"><anchor>외교 정책</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EC.99.B8.EA.B5.90_.EC.A0.95.EC.B1.85</link></sublink>
      <sublink linktype="nav"><anchor>대한민국과의 관계</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EB.8C.80.ED.95.9C.EB.AF.BC.EA.B5.AD.EA.B3.BC.EC.9D.98_.EA.B4.80.EA.B3.84</link></sublink>
      <sublink linktype="nav"><anchor>퇴임 이후</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.ED.87.B4.EC.9E.84_.EC.9D.B4.ED.9B.84</link></sublink>
      <sublink linktype="nav"><anchor>평가</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.ED.8F.89.EA.B0.80</link>   </sublink>
      <sublink linktype="nav"><anchor>참고 문헌</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EC.B0.B8.EA.B3.A0_.EB.AC.B8.ED.97.8C</link></sublink>
      <sublink linktype="nav"><anchor>바깥 고리</anchor><link>http://ko.wikipedia.org/wiki/%EC%A7%80%EB%AF%B8_%EC%B9%B4%ED%84%B0#.EB.B0.94.EA.B9.A5_.EA.B3.A0.EB.A6.AC</link></sublink>
      </links>
      </doc>
  kowiki-latest-all-titles.gz
    : wiki 타이틀 목록
  kowiki-latest-all-titles-in-ns0.gz
    : wiki 타이틀 목록(ns0가 좀더 적은 범위)
  kowiki-latest-category.sql.gz
    : 분류(category) 데이터를 mysql로 덤프한 결과. 아래와 같은 스키마를 가진다. 
      CREATE TABLE `category` (
      `cat_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
      `cat_title` varbinary(255) NOT NULL DEFAULT '',
      `cat_pages` int(11) NOT NULL DEFAULT '0',
      `cat_subcats` int(11) NOT NULL DEFAULT '0',
      `cat_files` int(11) NOT NULL DEFAULT '0',
      PRIMARY KEY (`cat_id`),
      UNIQUE KEY `cat_title` (`cat_title`),
      KEY `cat_pages` (`cat_pages`)
      )
    : 예) 'http://ko.wikipedia.org/wiki/분류:대한민국의_보물' 

  ```

- Mappings Wikipedia to DBpedia
  - [how to](http://mappings.dbpedia.org/index.php/Main_Page)
  - wikipage를 만들때부터 DBpedia의 ontology 정보에 맞춰서 infobox를 기술해줘야한다는 의미