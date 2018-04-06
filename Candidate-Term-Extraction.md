JATE2 supports three types of term candidate extraction including Part-of-Speech (PoS) pattern based, Noun Phrase (NP) chunking based and N-gram based. The core idea of JATE2 is to integrate candidate extraction with Solr at index-time. To support the query of frequency info of all the terminology units (particularly for Multi-Word Terms) required by various statistical ranking algorithms, we need to two fields. The first field is for indexing raw text into term candidates. The second field is for indexing raw text into n-grams with n-gram ranges covering all the term candidate lengths.

So, each type of setting of term candidate extraction needs two fields. The following gives default/demo setting for n-grams indexing field and the three types of candidate indexing field.

### N-gram indexing field
```
<!-- Field to index text with n-gram tokens. These are used as a field to lookup information
          including frequency, offsets, etc. for candidate terms from the candidate term's field
          (default=jate_cterms). Must be indexed, termVectors and termOffsets set to true-->

<field name="jate_ngraminfo" type="jate_text_2_ngrams" indexed="true" stored="false" multiValued="false"
               termVectors="true" termPositions="true" termOffsets="true"
               termPayloads="true"/>

<fieldType name="jate_text_2_ngrams" class="solr.TextField" positionIncrementGap="100">
    <analyzer type="index">
    <!-- html unicode character filter for irregular text -->
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0027" replacement=" ' " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000a" replacement=" \\n " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0009" replacement=" \\t " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0008" replacement=" \\b " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000d" replacement=" \\r " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000c" replacement=" \\f " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0022" replacement=" &quot; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u005c" replacement=" \\ " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003c" replacement=" &lt; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003e" replacement=" &gt; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003d" replacement=" = " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0026" replacement=" &amp; " />

        <charFilter class="solr.HTMLStripCharFilterFactory"/>
        <tokenizer class="org.apache.lucene.analysis.jate.OpenNLPTokenizerFactory"
                   sentenceModel="en-sent.bin"
                   tokenizerModel="en-token.bin"/>
        <filter class="solr.ASCIIFoldingFilterFactory"/>
        <filter class="org.apache.lucene.analysis.jate.OpenNLPPOSTaggerFactory"
                posTaggerClass="uk.ac.shef.dcs.jate.nlp.opennlp.POSTaggerOpenNLP"
                posTaggerModel="en-pos-maxent.bin"/>
        <filter class="org.apache.lucene.analysis.jate.ComplexShingleFilterFactory" minTokens="2" maxTokens="6"
                maxCharLength="40" minCharLength="2" removeLeadingStopWords="true"
                removeTrailingStopWords="true" removeLeadingSymbolicTokens="true"
                removeTrailingSymbolicTokens="true"
                stripAnySymbolChars="false"
                stripLeadingSymbolChars="true" stripTrailingSymbolChars="true"
                stopWords="stopwords.txt" stopWordsIgnoreCase="true"
                outputUnigrams="true" outputUnigramsIfNoShingles="false" tokenSeparator=" "/>
        <filter class="solr.LowerCaseFilterFactory"/>
        <filter class="org.apache.lucene.analysis.jate.PunctuationRemoverFactory" stripAnySymbols="false"
                stripLeadingSymbols="true" stripTrailingSymbols="true"/>
        <filter class="org.apache.lucene.analysis.jate.EnglishLemmatisationFilterFactory"
                lemmaResourceDir="lemmatiser"/>
        <filter class="solr.StopFilterFactory" ignoreCase="true" words="stopwords.txt"
                enablePositionIncrements="true"/>
    </analyzer>
</fieldType>


```
### PoS based
```
<!-- Field to index text with candidate terms. Must be indexed, and termVectors set to true-->
<field name="jate_cterms" type="jate_text_2_terms" indexed="true" stored="false" multiValued="false"
               termVectors="true"/>

<!--a configuration for PoS based candidate extraction-->
<fieldType name="jate_text_2_terms" class="solr.TextField" positionIncrementGap="100">
    <analyzer type="index">
        <!-- html unicode character filter for irregular text -->
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0027" replacement=" ' " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000a" replacement=" \\n " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0009" replacement=" \\t " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0008" replacement=" \\b " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000d" replacement=" \\r " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000c" replacement=" \\f " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0022" replacement=" &quot; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u005c" replacement=" \\ " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003c" replacement=" &lt; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003e" replacement=" &gt; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003d" replacement=" = " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0026" replacement=" &amp; " />

        <charFilter class="solr.HTMLStripCharFilterFactory"/>
        <tokenizer class="org.apache.lucene.analysis.jate.OpenNLPTokenizerFactory"
                   sentenceModel="en-sent.bin"
                   tokenizerModel="en-token.bin"/>
        <filter class="solr.ASCIIFoldingFilterFactory"/>
        <filter class="org.apache.lucene.analysis.jate.OpenNLPPOSTaggerFactory"
                posTaggerClass="uk.ac.shef.dcs.jate.nlp.opennlp.POSTaggerOpenNLP"
                posTaggerModel="en-pos-maxent.bin"/>
        <filter class="org.apache.lucene.analysis.jate.OpenNLPRegexChunkerFactory"
                posTaggerClass="uk.ac.shef.dcs.jate.nlp.opennlp.POSTaggerOpenNLP"
                posTaggerModel="en-pos-maxent.bin"
                patterns="aclrdtec.patterns"
                minTokens="1" maxTokens="5"
                maxCharLength="40" minCharLength="1" removeLeadingStopWords="true"
                removeTrailingStopWords="true" removeLeadingSymbolicTokens="true"
                removeTrailingSymbolicTokens="true"
                stripAnySymbolChars="false"
                stripLeadingSymbolChars="true" stripTrailingSymbolChars="true"
                stopWords="stopwords.txt" stopWordsIgnoreCase="true"/>
         <filter class="solr.LowerCaseFilterFactory" />
         <filter class="org.apache.lucene.analysis.jate.EnglishLemmatisationFilterFactory"
                 lemmaResourceDir="lemmatiser"/>
         <filter class="solr.StopFilterFactory" ignoreCase="true" words="stopwords.txt" enablePositionIncrements="true" />
    </analyzer>
</fieldType>
```

### NP Chunking based 
```
<!-- Field to index text with candidate terms. Must be indexed, and termVectors set to true-->
<field name="jate_cterms" type="jate_text_2_terms" indexed="true" stored="false" multiValued="false"
       termVectors="true"/>

<!--a configuration for NP Chunking based candidate extraction-->
<fieldType name="jate_text_2_terms" class="solr.TextField" positionIncrementGap="100">
    <analyzer type="index">
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0027" replacement=" ' " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000a" replacement=" \\n " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0009" replacement=" \\t " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0008" replacement=" \\b " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000d" replacement=" \\r " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000c" replacement=" \\f " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0022" replacement=" &quot; " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u005c" replacement=" \\ " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003c" replacement=" &lt; " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003e" replacement=" &gt; " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003d" replacement=" = " />
       <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0026" replacement=" &amp; " />

       <charFilter class="solr.HTMLStripCharFilterFactory"/>
       <tokenizer class="org.apache.lucene.analysis.jate.OpenNLPTokenizerFactory"
                  sentenceModel="en-sent.bin"
                  tokenizerModel="en-token.bin"/>
       <filter class="solr.ASCIIFoldingFilterFactory"/>
       <filter class="org.apache.lucene.analysis.jate.OpenNLPPOSTaggerFactory"
               posTaggerClass="uk.ac.shef.dcs.jate.nlp.opennlp.POSTaggerOpenNLP"
               posTaggerModel="en-pos-maxent.bin"/>
       <filter class="org.apache.lucene.analysis.jate.OpenNLPNounPhraseFilterFactory"
               chunkerModel="en-chunker.bin"
               minTokens="1" maxTokens="5"
               maxCharLength="40" minCharLength="1" removeLeadingStopWords="true"
               removeTrailingStopWords="true" removeLeadingSymbolicTokens="true"
               removeTrailingSymbolicTokens="true"
               stopWords="stopwords.txt" stopWordsIgnoreCase="true"/>
       <filter class="solr.LowerCaseFilterFactory"/>
       <filter class="org.apache.lucene.analysis.jate.PunctuationRemoverFactory" stripAnySymbols="false"
               stripLeadingSymbols="true" stripTrailingSymbols="true"/>
       <filter class="org.apache.lucene.analysis.jate.EnglishLemmatisationFilterFactory"
               lemmaResourceDir="lemmatiser"/>
       <filter class="solr.StopFilterFactory" ignoreCase="true" words="stopwords.txt"
               enablePositionIncrements="true"/>
   </analyzer>
</fieldType>
```

### N-gram based 
```
<!-- Field to index text with candidate terms. Must be indexed, and termVectors set to true-->
<field name="jate_cterms" type="jate_text_2_terms" indexed="true" stored="false" multiValued="false"
               termVectors="true"/>

<fieldType name="jate_text_2_terms" class="solr.TextField" positionIncrementGap="100">
   <analyzer type="index">
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0027" replacement=" ' " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000a" replacement=" \\n " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0009" replacement=" \\t " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0008" replacement=" \\b " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000d" replacement=" \\r " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u000c" replacement=" \\f " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0022" replacement=" &quot; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u005c" replacement=" \\ " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003c" replacement=" &lt; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003e" replacement=" &gt; " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u003d" replacement=" = " />
        <charFilter class="solr.PatternReplaceCharFilterFactory" pattern="\\u0026" replacement=" &amp; " />

       <charFilter class="solr.HTMLStripCharFilterFactory"/>
       <tokenizer class="solr.StandardTokenizerFactory" />
       <filter class="solr.ASCIIFoldingFilterFactory"/>
       <filter class="org.apache.lucene.analysis.jate.OpenNLPPOSTaggerFactory"
               posTaggerClass="uk.ac.shef.dcs.jate.nlp.opennlp.POSTaggerOpenNLP"
               posTaggerModel="en-pos-maxent.bin"/>
       <filter class="solr.LowerCaseFilterFactory"/>
       <filter class="org.apache.lucene.analysis.jate.ComplexShingleFilterFactory" minTokens="2" maxTokens="5"
               maxCharLength="50" minCharLength="2" removeLeadingStopWords="true"
               removeTrailingStopWords="true" removeLeadingSymbolicTokens="true"
               removeTrailingSymbolicTokens="true"
               stripAnySymbolChars="false"
               stripLeadingSymbolChars="true" stripTrailingSymbolChars="true"
               stopWords="stopwords.txt" stopWordsIgnoreCase="true"
               outputUnigrams="true" outputUnigramsIfNoShingles="false" tokenSeparator=" "/>
       <filter class="org.apache.lucene.analysis.jate.EnglishLemmatisationFilterFactory"
               lemmaResourceDir="lemmatiser"/>
       <filter class="solr.StopFilterFactory" ignoreCase="true" words="stopwords.txt"
               enablePositionIncrements="true"/>
    </analyzer>
</fieldType>
```

### Options of analysis chain setting in schema

tokenisation:

1. ```<tokenizer class="solr.StandardTokenizerFactory" />```
2. ```<filter class="org.apache.lucene.analysis.jate.OpenNLPPOSTaggerFactory"    
           posTaggerClass="uk.ac.shef.dcs.jate.nlp.opennlp.POSTaggerOpenNLP" posTaggerModel="en-pos-maxent.bin"/>```

term stemming/Lemmatisation:

1. ```<filter class="solr.EnglishMinimalStemFilterFactory"/>```
2. ```<filter class="org.apache.lucene.analysis.jate.EnglishLemmatisationFilterFactory" lemmaResourceDir="lemmatiser"/>```

term ngram generator:

1. ```<filter class="org.apache.lucene.analysis.jate.ComplexShingleFilterFactory" minTokens="2" maxTokens="6"
                        maxCharLength="40" minCharLength="2" removeLeadingStopWords="true"
                        removeTrailingStopWords="true" removeLeadingSymbolicTokens="true"
                        removeTrailingSymbolicTokens="true"
                        stripAnySymbolChars="false"
                        stripLeadingSymbolChars="true" stripTrailingSymbolChars="true"
                        stopWords="stopwords.txt" stopWordsIgnoreCase="true"
                        outputUnigrams="true" outputUnigramsIfNoShingles="false" tokenSeparator=" "/>```
2. ```<filter class="solr.ShingleFilterFactory" minShingleSize="2" maxShingleSize="6"
	      outputUnigrams="true" outputUnigramsIfNoShingles="false"   
              tokenSeparator=" "/>```

