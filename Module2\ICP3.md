ICP 3:

Problem Statement:

Part –1:

1.Import the dataset and create data framesdirectly on import.
2.Save data to file.
3.Check for Duplicate records in the dataset.
4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 
5.Use Groupby Query based ontreatment.

Part –2:

1.Apply the basic queries related to Joins and aggregate functions (at least 2)
2.Write a query to fetch 13th Row in the dataset.

Part –3:(bonus)

1.Write aparseLinemethod to split the comma-delimited row and create a Data frame.
2.Show difference between SQLcontext and HiveContext using data frames.Create hive table import the dataset to hive table and import the data as data frames.

1.**Import the dataset and create data frames directly on import. **

spark = SparkSession \
    .builder \
    .appName("Python Spark SQL basic example") \
    .config("spark.some.config.option", "some-value") \
    .getOrCreate()
sc = SparkContext.getOrCreate()
df = spark.read.csv("C:\\Users\\S V S K REDDY\\Downloads\\survey.csv", header=True);
df.show()


2.**Save data to file.**

df.write.csv("C:\\Users\\S V S K REDDY\\Downloads\\output.csv");


3.**Check for Duplicate records in the dataset.**

df.dropDuplicates()
df.show()

4.**Apply Union operation on the dataset and order the output by CountryName alphabetically. **

df1 = df.limit(5)
df2 = df.limit(10)
unionDf = df1.unionAll(df2)
unionDf.show()

unionDf.orderBy('Country').show()

5.**Use Groupby Query based ontreatment.**

df.groupBy("treatment").count().show()


**Part-2:**

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

sqlDF = spark.sql("SELECT max(`Age`) FROM survey")
sqlDF.show()

sqlDF = spark.sql("SELECT avg(`Age`) FROM survey")
sqlDF.show()

sqlDF = spark.sql("SELECT Sum(`Age`) FROM survey")
sqlDF.show()

sqlDF = spark.sql("SELECT min(`Age`) FROM survey")
sqlDF.show()

2.Write a query to fetch 13th Row in the dataset. 

df13=df.take(13)
print(df13[-1])

Bonus:

def getdata():
    return pd.read_csv("C:\\Users\\Kruthika\\PycharmProjects\\M2_ICP_3\\survey.csv",sep=',')
dfd=spark.udf.register('GATE_TIME',getdata())
dfd.registerTempTable("survey")
df.createOrReplaceTempView("survey")
#df.registerTempTable("survey")

Limitations:

