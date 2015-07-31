###### misc
- [x] Output formatting
- [ ] trec_eval foo

###### Term-weighting
  - [ ] 01
  - [x] tf
  - [x] tf x idf
  - [x] tf x idf / length
- [ ] Uniform weighting interface, say, `f(x,y,z,...,option)`

###### Parsing
  - 4 kinds of parsers:  
    (DOCNO is always excluded)
    - [ ] Within DOC
    - [ ] Within DOC minus tags themselves, keep tag contents
    - [ ] Within TEXT
    - [ ] Within TEXT minus tags themselves, keep tag contents
  - [ ] Uniform parser interface, say, `f(x,y,z,...,option)`
  - [ ] stopping
  - [ ] stemming

###### Evaluation
  - Measures
    - [x] num_rel
    - [x] num_ret
    - [x] num_rel_ret
    - [x] recall
    - [x] precision
    - [ ] MAP
  - Analysis
    - [ ] [R](R ref)
    - [ ] Recall-precision graphs
    - [ ] Box plots

###### Efficiency
  - [profilers](Profilers)
    - [x] foo
    - [ ] AWK the unwieldy cProfile output
    - [ ] R to analyze
  - [ ] Graphical analysis
  - [ ] Optimization