**ICP5:**

**Graph Frames and GraphX:**

**Part –1:**

1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

2.Concatenate chunks into list & convert to DataFrame.

3.Remove duplicates.

4.Name Columns.

5.Output DataFrame.

6.Create vertices.

7.Show some vertices.

8.Show some edges.

9.Vertex in-Degree.

10.Vertex out-Degree.

11.Apply the motif findings.

**Bonus**

1.Vertex degree.

2.what are the most common destinations in the dataset from location to location.

3.what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

4.Save graphs generated to a file.



**Configurations:**

1.Download the jar file and place it in the project directory

  https://spark-packages.org/package/graphframes/graphframes

2.Update the version in the build.sbt file



1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/1.PNG)

2.Concatenate chunks into list & convert to DataFrame

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/2.PNG)

3.Remove duplicates

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/3.PNG)

4.Name Columns

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/4.PNG)

5.Output DataFrame

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/dataframeoutput.PNG)

6.Create Vertices.

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/6.PNG)

7.Show some vertices

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/71.PNG)

8.Show some edges

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/Edges.PNG)


9.Vertex in-Degree

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/Indegree.PNG)

10.Vertex Out-Degree

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/outDegree.PNG)

11.Apply the motif findings.

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/Motifoutput.PNG)

**Bonus1:**

1.Vertex degree

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/bonus-1.PNG)

2.what are the most common destinations in the dataset from location to location.

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/bonus-2.PNG)

3.what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/Bonus-3.PNG)

4.Save graphs generated to a file.

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP5/Screenshots/Bonus4.PNG)


**Features:**

1.Python, Java & Scala APIs: GraphFrames provide uniform APIs for all 3 languages. For the first time, all algorithms in GraphX are available from Python & Java.

2.Powerful queries: GraphFrames allow users to phrase queries in the familiar, powerful APIs of Spark SQL and DataFrames.

3.Saving & loading graphs: GraphFrames fully support DataFrame data sources, allowing writing and reading graphs using many formats like Parquet, JSON, and CSV.

**Limitations:**

1.Apache Spark GraphX is ment to execute graph statistical functions such as PageRank. It is not ment to store and query information such as names and addresses.

2.It is based on immutable spark RDDs.



