JATE2 supports three types of term candidate extraction including Part-of-Speech (PoS) pattern based, noun phrase chunking based and N-gram based. The core idea of JATE2 is to integrate term extraction with Solr at index-time. To support the query of frequency info of all the terminology units (particularly for Multi-Word Terms) required by various statistical algorithms, we need to two fields. One field is for indexing raw text into term candidates. Another field is for indexing raw text into n-grams with n-gram ranges covering all the term candidate lengths.

So, each type of setting of term candidate extraction needs two fields. The following gives default/demo setting for the three types.

### PoS based
```
<!-- Field to index text with n-gram tokens. These are used as a field to lookup information
          including frequency, offsets, etc. for candidate terms from the candidate term's field
          (default=jate_cterms). Must be indexed, termVectors and termOffsets set to true-->

 <field name="jate_ngraminfo" type="jate_text_2_ngrams" indexed="true" stored="false" multiValued="false"
               termVectors="true" termPositions="true" termOffsets="true"
               termPayloads="true"/>

  <!-- Field to index text with candidate terms. Must be indexed, and termVectors set to true-->
   <field name="jate_cterms" type="jate_text_2_terms" indexed="true" stored="false" multiValued="false"
               termVectors="true"/>

```