In Class programming: 3

Problem Statements:

    Create a Map-Reduce Program to perform the task of matrix multiplication.

Features:

    Two input files are passed separately and retrieved using command " hadoop jar /home/cloudera/IdeaProjects/MatrixMultiplication/out/artifacts/MatrixMultiplication_jar/MatrixMultiplication.jar/ MatrixMultiplication /ICP3/input/* /ICP3/output2/

Input:

![](https://github.com/saikumarreddys/BDP/blob/master/ICP_3/Screenshots/in_1.JPG)

![](https://github.com/saikumarreddys/BDP/blob/master/ICP_3/Screenshots/in_2.JPG)

Output:

![](https://github.com/saikumarreddys/BDP/blob/master/ICP_3/Screenshots/OP.JPG)


Configurations:

    1.create the project and add the JAR files to it using the following steps:
        create new java project > file > ProjectStructure > modules > Dependencies > Add external libraries> usr> lib>    hadoop>(All hadoop libraries)
    2.Add external libraries> usr> lib> hadoop>client>(All hadoop libraries)>finish
    export the project as a jar file using the following steps:
        file > ProjectStructure > Artifacts > Add Jar file.

Limitations:

    It can perform matrix multiplication for limited matrix count.

References:

1.https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html