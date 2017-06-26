## Use case 1: Benchmarking ATE algorithms

Precision (Top K precision), recall and [F1-measure](https://en.wikipedia.org/wiki/F1_score) are the commonly used metrics to evaluate ATE algorithms. Two test demo *uk.ac.shef.dcs.jate.app.AppATEGENIATest* and *uk.ac.shef.dcs.jate.app.AppATEACLRDTECTest* shows examples of various settings,parameters and run of >10 ATE algorithms for an existing corpus and how to benchmark your customised algorithm with a gold-standards. Details benchmarking for the various performance of JATE2.0 are shared and published in [LREC2016](http://lrec2016.lrec-conf.org/en/).

## Use case 2: Use JATE2.0 as Content Analysis Tool (CAT) for your legacy content management

In many situations of a large organisation, useful documents are legacy data and distributed in various information silo (e.g., lessons learned database, lotus notes email system, corporate wiki site). There is no central index for information retrieval. And the user need to know roughly where the target resides, which also end up with inefficient keywords search (or impossible for searching due to no indexing for those content). Moreover, commonly used free-tagging system (Web 2.0 technique) are not effective knowledge management solution in enterprise context, due to: 1) limited number of contributors; 2) ambiguous and uncontrolled meaning of the tag; 3) time constraints; 

You can make use of Apache Solr as its backend to index and store your legacy corpus. JATE2.0 can directly work with Solr index engine as a plugin and enrich your legacy content with domain-specific terminologies (as tags). JATE2.0 will perform full corpus analysis with >11 popular ATE algorithm supported. The terminologies will automatically be indexed with your documents and used with faceted navigation/search to get deep insight of your domain knowledge. The terms are filtered and normalised so that the ambiguity of meaning are minimised. The filtered domain terminologies can also be exported to support further knowledge engineering work and very useful for maintain your **enterprise glossary/terminology**. The multi-word terms automatically populated can help to summarise your content and show the **'aboutness'** of your corpus.

JATE2.0 are also flexible and easy-to-use with your existing Solr engine. Just few steps of configuration with your Solr engine, you can fire off HTTP request to your Solr server. JATE2.0 will automatically perform ATE analysis and re-index on your existing indexes.

## Use case 3: Use JATE2.0 for concept driven cause analysis

JATE2.0 can be used by domain experts/non-experts in industry as a useful tool for cause analysis. The motivation of the scenario is that domain experts usually rely on text analytics to understand, e.g., why a rail is rejected ? what is the common reason causing the rejection ? what lesson learned for a task, etc. It is useful to understand various types of potential factors and actions that lead to the failures of products and their correlations from your unstructured data. This use case is closely related to **Use case 2**, but JATE2.0 can be leveraged in a different way.

Specifically, the user can collect, select and update product/cause related unstructured data from wide variety of data sources and prepared for deep analysis. For instance, data containing information pertaining to discussion of several types of rejection or failures are very useful for further analysis. 

Term extraction can be seen as a precursor to **business intelligence** which can be enabled by analysing and linking domain relevant concepts to failures/causes from textual data. JATE2.0 can be leveraged to extract the important topics and concepts from the discussion about failures and products in the messages (e.g., Lotus notes), as a way of analyzing the causes. Identified terms/concepts can further be leveraged to support concept focused cause analysis, which can be achieved by 1) **terminology driven** (with misspellings, synonyms and variation handled by the system) and 2) **faceted search and navigation**.

Faceted Search/Navigation can be used in conjunction with terminology sets that are automatically extracted and used for navigation, which enables concept focused cause analysis. This can be improved by combining multi-faceted overview with user defined tags for fine-grained classification of your corpus (e.g., author, category, site, product type).

Closely related concepts will be automatically suggested, highlighted (also provides sort of **text summarisation**). This provides two benefits: 1) help to analyse correlated concepts/causes; 2) concepts about potential causes with high co-occurrence may expose some evidences of a cause and rejection association. To get a deep insight of the situation, user (domain experts) can click on a concept to do a subsequent search, focusing on the concept through the cause analysis process.

As a result, the association-based analysis can be a useful text processing based cause analysis tool/practice:
1) help domain experts focus on concepts rather than keywords and content filtering;
2) facilitate the knowledge discovery process;
3) can be applied to many other scenarios;

## Use case 4: Use JATE2.0 for enterprise terminology management
 JATE2.0 can be used simply as a terminology extraction tool to generate your domain-specific terminologies. You can further maintain your corporate glossary list from your legacy corpus or existing content management system.

The program may be used on a monthly or yearly basis. New terms can be collected and enrich existing term/glossary resource.  Combining with Solr web UI, terms can be viewed with concordances and linked to the text, which will be greatly helpful for terminologists.  

## Use case 5: Use JATE2.0 ATE algorithms as scoring metrics to boost query
**[Index-time boosts]** can increase score for specific documents that match a query. JATE2.0 supports **index-time boosts** by using various ATE weighted scores as boost value for finalised candidate terms. This is supported in plugin mode. To enable the boosting, you need to set both ```indexTerm``` and ```boosting``` to true in request handler. For more configuration details, please refer to the plugin mode in [Quick Start](https://github.com/ziqizhang/jate/wiki/Quick-start).
 
## Use case 6: Use JATE2.0 for human translation
[Automatic Terminology Extraction] are very useful starting point for a human terminologist or translator. JATE2.0 can work with very large corpus efficiently. It is also easy-to-use and highly configurable for various different domains and languages. With more than 10 statistic algorithms, JATE2.0 can be simply used to give a large corpus as input. Important/Domain-specific terms will be identified,extracted, normalised, ranked and exported with scores into a external file. Term export only supports json format in current (beta) version.

Advantages:
* various supported file formats (thanks to Apache Tika)
* configurable to support multiple languages (default to English)
* high performance and scalable to large scale of unstructured data (thanks to Apache Solr)
* high configurability to support customisation for various different domains/languages (thanks to Apache Solr)
  
  JATE2.0 is highly modular and runs as a information processing pipeline. Various modules in the ATE pipeline serves as Solr plugins and can be easily changed/configured (e.g., candidate term sequence pattern, pre-filtering, ranking algorithms, post-filtering).

* Supports both multi-word expression and one-word terms with state-of-the-art candidate extraction techniques (thanks to Apache OpenNLP)


## Use case 7: Use JATE2.0 for knowledge engineering
JATE2.0 can be used as concept extraction tool to support the creation of a domain ontology or a terminology base. The advantage of ATR is that it generates domain-knowledge (in the form of domain specificity of terms) without relying on the availability of domain-specific external resources. Users can take domain-specific corpus as input and use JATE2.0 to generate normalised terms/concepts as a starting points for further ontology engineering. For example, Jiang et al. (2006), Nenadić et al.(2003) and Saha et al. (2009) apply ATR to extract domain-specific terms and use them as lookup-lists or gazetteers in the context of a classification task (classifying mentions of entities in the corpus). In order to reduce noise, JATE2.0 can help to apply ATR algorithms to compute a domain-specificity score for each term candidate, and use the scores to produce a ranked list of terms. The term's rank can also be used as a feature for the learning algorithm. Future version will support to import output to Protege or work as a plugin to Protege. 








<Reference:>

[Index-time boosts]: <https://wiki.apache.org/solr/SolrRelevancyFAQ>
[Automatic Terminology Extraction]: <https://en.wikipedia.org/wiki/Terminology_extraction>

Jiang, W., Guan, Y., Wang, X. (2006). Improving feature extraction in named entity recognition based on maximum entropy model. In Proceedings of the 5th International conference on machine learning and cybernetics.

Nenadić, G., Rice, S., Spasić, I., Ananiadou, S., Stapley, B. (2003). Selecting text features for gene name classification: from documents to terms. In Proceedings of ACL workshop on NLP in biomedicine, 13, pp. 121-128.

Saha, S., Sarkar, S. & Mitra, P. (2009). Feature selection techniques for maximum entropy based biomedical named entity recognition, Journal of biomedical informatics, 42(5), pp.905-911

\<TO BE CONTINUED\>