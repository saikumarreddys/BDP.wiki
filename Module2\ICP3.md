**ICP 3:**

**Problem Statement:**

**Part –1:**

1.Import the dataset and create data framesdirectly on import.

2.Save data to file.

3.Check for Duplicate records in the dataset.

4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 

5.Use Groupby Query based ontreatment.

**Part –2:**

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

2.Write a query to fetch 13th Row in the dataset.

**Part –3:(bonus)**

1.Write aparseLinemethod to split the comma-delimited row and create a Data frame.


2.Show difference between SQLcontext and HiveContext using data frames.Create hive table import the dataset to hive table and import the data as data frames.


**1.Import the dataset and create data frames directly on import.**


spark = SparkSession \
    .builder \
    .appName("Python Spark SQL basic example") \
    .config("spark.some.config.option", "some-value") \
    .getOrCreate()
sc = SparkContext.getOrCreate()
df = spark.read.csv("C:\\Users\\S V S K REDDY\\Downloads\\survey.csv", header=True);
df.show()
![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP31.JPG)

2.**Save data to file.**


df.write.csv("C:\\Users\\S V S K REDDY\\Downloads\\output.csv");


3.**Check for Duplicate records in the dataset.**

df.dropDuplicates()
df.show()

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP32.JPG)


4.**Apply Union operation on the dataset and order the output by CountryName alphabetically. **

df1 = df.limit(5)
df2 = df.limit(10)
unionDf = df1.unionAll(df2)
unionDf.show()

unionDf.orderBy('Country').show()

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP33.JPG)


5.**Use Groupby Query based ontreatment.**

df.groupBy("treatment").count().show()

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP34.JPG)


**Part-2:**

**1.Apply the basic queries related to Joins and aggregate functions (at least 2)**


sqlDF = spark.sql("SELECT max(`Age`) FROM survey")
sqlDF.show()

sqlDF = spark.sql("SELECT avg(`Age`) FROM survey")
sqlDF.show()

sqlDF = spark.sql("SELECT Sum(`Age`) FROM survey")
sqlDF.show()

sqlDF = spark.sql("SELECT min(`Age`) FROM survey")
sqlDF.show()


![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP35.JPG)




**Join:**

joined_df = df1.join(df2, df1.Country == df2.Country)
joined_df.show()

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP36.JPG)


**2.Write a query to fetch 13th Row in the dataset. **

df13=df.take(13)
print(df13[-1])

![](https://github.com/saikumarreddys/BDP/blob/master/Module2/ICP3/Screenshots/M2ICP38.JPG)



**Bonus:**

def getdata():
    return pd.read_csv("C:\\Users\\Kruthika\\PycharmProjects\\M2_ICP_3\\survey.csv",sep=',')
dfd=spark.udf.register('GATE_TIME',getdata())
dfd.registerTempTable("survey")
df.createOrReplaceTempView("survey")
#df.registerTempTable("survey")

**Limitations:**

1.It is not type safe.

2.Domain object cannot be regenerated from it.
