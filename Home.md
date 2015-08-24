##### Edits
  - make get() work only on the terms from a query
  - compute n while walking through docs (useful?)
  - plug n using a key 'n' into terms{{}} (worthwhile?)
  - how about N?

Timing the code with the following modifications added one after the other.
  - as it is
  - dict look-up for stop-word removal in findTerms()
  - one-shot split() in formatText()
  - use byte-offsets instead of xml()

###### misc
- DISK 4, 5 document length distribution
  -  Using byte lengths from the offsets file.
  -  Term lengths obtained after the parsing and tokenizing the text.
- Refactor code into index, retrieve and eval.
- trec_eval foo
-  Topic 387 'radioactive waste'; how document ranking changes across tf and tf-idf models.
   Apparently, documents with the word 'radioactive' only (and not 'waste') is interfering with the ranking.

[Parsers](Parsers)  
[Term Weighting](Term Weighting)  
[Evaluation] (Evaluation)
[Analysis](Analysis)  
Profile Python code
`python -m cProfile search.py <cmd line args...>`