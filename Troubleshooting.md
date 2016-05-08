### Failed to execute goal on project jate: Could not resolve dependencies for project uk.ac.shef.dcs:jate:jar:2.0-alpha-SNAPSHOT: Could not find artifact edu.drexel:dragontool:jar:1.3.3 in oss-sonatype (https://oss.sonatype.org/content/repositories/snapshots/)

To install the dragon library into your repository, you have to run ```mvn clean``` and then ```mvn install```

### ' You cannot set an index-time boost on an unindexed field, or one that omits norms'

This may happen if you choose to index filtered candidate terms with score as boosting value in plugin mode (i.e., indexTerm = true and boosting = true). You need to turn on **'omitNorms'** (set to 'false') in schema before you set the boosts.

Example setting as follows:
```
<field name="jate_domain_terms" type="string" indexed="true" stored="true" required="false" omitNorms="false" multiValued="true"/>
```

### 'org.apache.solr.common.SolrException: Error while creating field ...' when posting HTTP request for term ranking and indexing 

You may encounter with the ```NullPointerException``` error similar to the following stack traces:
```
Error while creating field 'jate_cterms{type=jate_text_2_terms,properties=indexed,tokenized,termVectors}' from value 'null'</str><str name="trace">org.apache.solr.common.SolrException: Error while creating field 'jate_cterms{type=jate_text_2_terms,properties=indexed,tokenized,termVectors}' from value 'null'
    at org.apache.solr.schema.FieldType.createField(FieldType.java:263)
    at org.apache.solr.schema.SchemaField.createField(SchemaField.java:114)
    at uk.ac.shef.dcs.jate.util.SolrUtil.copyFields(SolrUtil.java:50)
    at uk.ac.shef.dcs.jate.solr.CompositeTermRecognitionProcessor.candidateExtraction(CompositeTermRecognitionProcessor.java:43)
    at uk.ac.shef.dcs.jate.solr.TermRecognitionRequestHandler.handleRequestBody(TermRecognitionRequestHandler.java:230)
...
Caused by: java.lang.NullPointerException
    at org.apache.solr.schema.FieldType.createField(FieldType.java:261)
    ... 30 more
```

Please check your 'text' field. It usually happens when 'stored' is set to 'false'. This will cause no content will be further copied and processed.