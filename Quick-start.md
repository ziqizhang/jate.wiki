JATE2 is designed to provide a modular, scalable, configurable and ready-to-use text analysis tool by the integration with Apache Solr. This page walks through several examples to get you started as quick as possible.

## Step One - Install JDK 1.8 or later

JATE2 is based on JDK 1.8. Please download & install JAVA [1.8 or later](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

## Step Two - Install Apache Solr (Optional)

First, the prerequisite is to install Apache Solr. JATE2 is based on Apache Solr 5.3.0. Please download & install [5.3 or later](http://www.apache.org/dyn/closer.lua/lucene/solr). This is optional if you don't need to run JATE2 within your external Solr server (in the scenario of Plugin mode).

## Step Three - Get JATE2
Next, you need to get latest release of JATE2 via [Nexus Repository](https://oss.sonatype.org/content/repositories/snapshots/uk/ac/shef/dcs/jate/) or [Git](https://github.com/ziqizhang/jate/releases).

## Step Four - Set-up and configuration of Solr Core

JATE2 requires to set up a Solr core's instance directory for indexing documents and storing term statistics. JATE [testbed](https://github.com/ziqizhang/jate/tree/master/testdata/solr-testbed) contains two examples of Solr Core configuration for two different corpus.

## Step Five - Run App*.java with run-time parameters for specific ATE algorithm

Next, you need to run any support ATE program for your corpus. For example, to analyse a given corpus with CValue algorithm, you can run the following program from the command line :
 
```
java -cp <PATH>/jate-2.0-alpha-SNAPSHOT-jar-with-dependencies.jar uk.ac.shef.dcs.jate.app.AppCValue <OPTIONS> <SOLR_HOME_PATH> <SOLR_CORE_NAME> <JATE_PROPERTY_FILE> 
 ```

\<TO BE CONTINUE\>