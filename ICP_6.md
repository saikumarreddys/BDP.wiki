ICP 6:

Problem Statements:
1. Execute any 5 queries on the given film dataset
2. Execute any 5 queries on the given books dataset.

Bonus:

1.Use a new dataset or existing dataset

2.Perform partial match, fuzzy search and proximity search

Configurations:

1.solrctl instancedir --generate $HOME/solr_configs

2.solrctl instancedir --create newcollection  $HOME/solr_configs

3.solrctl instancedir --list

4.solrctl collection --create newcollection -s 1

Use Case 1:
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Book/ICP61stdatasetauthorcsv.JPG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Book/ICP61stdatasetgenrecsv.JPG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Book/ICP61stdatasetinstockcsv.JPG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Book/ICP61stdatasetpricecsv.JPG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Book/ICP61stdatasetseriescsv.JPG)

Use Case 2:

![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Films/ICP62nddatasetquery1.PNG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Films/ICP62nddatasetquery2.PNG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Films/ICP62nddatasetquery3.PNG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Films/ICP62nddatasetquery4.PNG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Films/ICP62nddatasetquery5.PNG)

Bonus:

![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Bonus/ICP6Bonus1.JPG)
![](https://github.com/saikumarreddys/BDP/blob/master/ICP6/Screenshots/Bonus/ICP6Bonus2.JPG)

Features:

1.Advanced Full-Text Search Capabilities

2.Highly Scalable and Fault Tolerant

Limitations:

1.Increased latency (sum of tracking and Solr replication latency).

2.Occasional large IO load to replicate large merges.

References:

1.https://www.cloudera.com/documentation/enterprise/5-12-x/topics/search_deploy_search_solrcloud.html

2.https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html
