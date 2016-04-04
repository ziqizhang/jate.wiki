JATE2 is designed to provide a modular, scalable, configurable and ready-to-use text analysis tool by the integration with Apache Solr. This page walks through several examples to get you started as quick as possible.

## Step 1 - Install JDK 1.8 or later

JATE2 is based on JDK 1.8. Please download & install JAVA [1.8 or later](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

## Step 2 - Install Apache Solr (Optional)

First, the prerequisite is to install Apache Solr. JATE2 is based on Apache Solr 5.3.0. Please download & install [5.3 or later](http://www.apache.org/dyn/closer.lua/lucene/solr). This is optional if you don't need to run JATE2 within your external Solr server (in the scenario of Plugin mode).

## Step 3 - Get JATE2
Next, you need to download latest release of JATE2 via [Nexus Repository](https://oss.sonatype.org) or [Git](https://github.com/ziqizhang/jate/releases).

## Step 4 - Set-up and configuration of Solr Core

JATE2 requires to set up a Solr core's instance directory for indexing documents and storing term statistics. JATE [testbed](https://github.com/ziqizhang/jate/tree/master/testdata/solr-testbed) contains two examples of Solr Core configuration for two different corpus.

## Step 5 - Run App*.java with run-time parameters for specific ATE algorithm

Next,to run any support ATE program for your corpus, just fire up the JATE standalone jar file from the command line:

```
java -cp jate-2.0-alpha-SNAPSHOT-jar-with-dependencies.jar <APP_ALGORITHM> <OPTIONS> <SOLR_HOME_PATH> <SOLR_CORE_NAME>
```
you can run JATE standalone application for a new corpus or an existing index. 

For example, to analyse a given corpus with CValue algorithm and default Solr setting in example core of "ACLRDTEC", you can run the following program from the command line :

```
java -cp <PATH>/jate-2.0-alpha-SNAPSHOT-jar-with-dependencies.jar uk.ac.shef.dcs.jate.app.AppCValue -corpusDir <CORPUS_DIR> -o cvalue-terms.json <JATE_HOME>/testdata/solr-testbed ACLRDTEC
 ```

Then, to rank and output weighted terms with a different algorithm (e.g., TF-IDF), you can simply change a different algorithm:

```
java -cp <PATH>/jate-2.0-alpha-SNAPSHOT-jar-with-dependencies.jar uk.ac.shef.dcs.jate.app.AppTFIDF -o tfidf-terms.json <JATE_HOME>/testdata/solr-testbed ACLRDTEC
```

The algorithms that can be run as standalone applications:

| Algorithm |  APP_ALGORITHM |  
|---|---|
| TTF  | uk.ac.shef.dcs.jate.app.AppTTF  |
| ATTF  | uk.ac.shef.dcs.jate.app.AppATTF.  |
| TTF-IDF  | uk.ac.shef.dcs.jate.app.AppTFIDF  |
| RIDF  | uk.ac.shef.dcs.jate.app.AppRIDF  |
| CValue  | uk.ac.shef.dcs.jate.app.AppCValue  |
| ChiSquare  |  uk.ac.shef.dcs.jate.app.AppChiSquare |
| RAKE  | uk.ac.shef.dcs.jate.app.AppRAKE  |
| Weirdness  | uk.ac.shef.dcs.jate.app.AppWeirdness |
| GlossEx  | uk.ac.shef.dcs.jate.app.AppGlossEx  |
| TermEx  | uk.ac.shef.dcs.jate.app.AppTermEx  |

Run-time parameters options for the standalone application:

| options | Expected Type | description |  
|------|---|---|
| -corpusDir | string  | The corpus directory that will be indexed, from where term candidate will be extracted, ranked and weighted. |
| -prop  | string  | jate.properties file(path) for the configuration of Solr schema. |
| -c  | boolean  | Expect 'true' or 'false'. This parameter specifies whether to collect term information for exporting, e.g., offsets in documents. Default is false. |
| -r  | string | Reference corpus frequency file (path) is required by AppGlossEx, AppTermEx and AppWeirdness. |
| -cf.t  | number  | This is a post-filtering setting. Cutoff score threshold for selecting terms. If multiple -cf.* parameters are set the preference order will be cf.t, cf.k, cf.kp. |
| -cf.k  |  number | This is a post-filtering setting. Cutoff top ranked K terms to be selected. If multiple -cf.* parameters are set the preference order will be cf.t, cf.k, cf.kp. |
| -cf.kp  | number  | This is a post-filtering setting. Cutoff top ranked K% terms to be selected. If multiple -cf.* parameters are set the preference order will be cf.t, cf.k, cf.kp. |
| -pf.mttf  | number | Pre-filter minimum total term frequency. |
| -pf.mtcf  | number  | Pre-filter minimum context frequency of a term (used by co-occurrence based methods). |
| -o  | string  | File (path) to save output. Only JSON output is supported now. |

\<TO BE CONTINUE\>