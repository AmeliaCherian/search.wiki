[Parsers](Parsers)  
[Term Weighting](Term Weighting)  
[Evaluation] (Evaluation)
[Analysis](Analysis)  

- trec_eval foo
- DISK 4, 5 document length distribution
  -  Using byte lengths from the offsets file.
  -  Term lengths obtained after the parsing and tokenizing the text.
-  Topic 387 'radioactive waste'; how document ranking changes across tf and tf-idf models.
   Apparently, documents with the word 'radioactive' only (and not 'waste') is interfering with the ranking.

Profile Python code
`python -m cProfile search.py <cmd line args...>`
