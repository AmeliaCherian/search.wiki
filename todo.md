###### misc
- trec_eval foo

###### Term-weighting
- 01
- tf
- tf x idf
- tf x idf / length

###### Parsing
- 4 kinds of parsers:
  (DOCNO is always excluded)
  -  Within DOC
  -  Within DOC minus tags themselves, keep tag contents
  -  Within TEXT
  -  Within TEXT minus tags themselves, keep tag contents
-  Uniform parser interface, say, `f(x,y,z,...,option)`
-  Stopping
   - lucene21
   - terrier733
-  Stemming
   - [Porter Stemmer](http://tartarus.org/martin/PorterStemmer/)

###### Evaluation
- Measures
  -  num_rel
  -  num_ret
  -  num_rel_ret
  -  recall
  -  precision
  -  MAP
- Analysis
  -  [R](R ref)
  -  Recall-precision graphs
  -  Box plots
  -  Topic 387 'radioactive waste'; how document ranking changes across tf and tf-idf models.
     Apparently, documents with the word 'radioactive' only (and not 'waste') is interfering with the ranking.

###### Efficiency
  - [profilers](Profilers)
    -  foo
    -  AWK the unwieldy cProfile output
    -  R to analyze
  -  Optimization