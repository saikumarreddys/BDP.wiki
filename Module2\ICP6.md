**ICP 6:**

**Graph Frames and GraphX Algorithms:**

**Part –1:**

1.Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.

2.Triangle Count.

3.Find Shortest Paths w.r.t. Landmarks.

4.Apply Page Rank algorithm on the dataset.5.Save graphs generated to a file.

**Bonus:**

1.Apply Label Propagation Algorithm.

2.Apply BFS algorithm.

**Configurations:**

1.Download the jar file and place it in the project directory

https://spark-packages.org/package/graphframes/graphframes

2.Update the version in the build.sbt file

**Part 1:**

**1.Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/1.PNG)

**2.Triangle Count.**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/Trianglecount.PNG)

**3.Find Shortest Paths w.r.t. Landmarks**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/ShortestDistance.PNG)

**4.Apply Page Rank algorithm on the dataset.**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/Pagerankvertices.PNG)

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/PagerankEdges%20(1).PNG)


**5.Save graphs generated to a file.**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/Saveedgesvertices.PNG)

**Bonus:**

**1.Apply Label Propagation Algorithm.**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/LabelPropagation.PNG)

**2.Apply BFS algorithm**

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP6/ScreenShots/BFS.PNG)


**Features:**

1.Python, Java & Scala APIs: GraphFrames provide uniform APIs for all 3 languages. For the first time, all algorithms in GraphX are available from Python & Java.

2.Powerful queries: GraphFrames allow users to phrase queries in the familiar, powerful APIs of Spark SQL and DataFrames.

3.Saving & loading graphs: GraphFrames fully support DataFrame data sources, allowing writing and reading graphs using many formats like Parquet, JSON, and CSV.


**Limitations:**

1.Apache Spark GraphX is ment to execute graph statistical functions such as PageRank. It is not ment to store and query information such as names and addresses.

2.It is based on immutable spark RDDs.


**References:**

1.https://spark.apache.org/docs/latest/graphx-programming-guide.html

2.https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala

