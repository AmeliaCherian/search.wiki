Edits
  - make get() work only on the terms from a query

Timing the code with the following modifications added one after the other.
  - as it is
  - tightening nested loop in findTerms()
  - one-shot split() in formatText()
  - replace xml() with a facility to read offsets file



###### misc
- trec_eval foo
- DISK 4, 5 document length distribution
  -  Using byte lengths from the offsets file.
  -  Term lengths obtained after the parsing and tokenizing the text.
-  Topic 387 'radioactive waste'; how document ranking changes across tf and tf-idf models.
   Apparently, documents with the word 'radioactive' only (and not 'waste') is interfering with the ranking.

[Parsers](Parsers)  
[Term Weighting](Term Weighting)  
[Evaluation] (Evaluation)
[Analysis](Analysis)  
Profile Python code
`python -m cProfile search.py <cmd line args...>`
