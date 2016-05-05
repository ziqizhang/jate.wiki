### Failed to execute goal on project jate: Could not resolve dependencies for project uk.ac.shef.dcs:jate:jar:2.0-alpha-SNAPSHOT: Could not find artifact edu.drexel:dragontool:jar:1.3.3 in oss-sonatype (https://oss.sonatype.org/content/repositories/snapshots/)

To install the dragon library into your repository, you have to run ```mvn clean``` and then ```mvn install```

### ' You cannot set an index-time boost on an unindexed field, or one that omits norms'

This may happen if you choose to index filtered candidate terms with score as boosting value in plugin mode (i.e., indexTerm = true and boosting = true). You need to turn on **'omitNorms'** (set to 'false') in schema before you set the boosts.

Example setting as follows:
```
<field name="jate_domain_terms" type="string" indexed="true" stored="true" required="false" omitNorms="false" multiValued="true"/>
```