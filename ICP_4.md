ICP4:

Problem Statements:

1.Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.

2.Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.

Bonus:

3.Split the Petrol or Olympics Data and perform a meaningful Join Operation on the Data.

4.Use where clause as condition in both Data.

Features:

Queries and Outputs:
1.what is the total amount of petrol in volume sold by every distributor?
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/petrol1stquery.JPG)

2..Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/petrol2ndquery.JPG)

3.Find real life 10 distributor name who sold petrol in the least amount?
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/petrol3rdquery.JPG)

4.The constraint to this query is the difference between volumeIN and volumeOuT is illegal in real life if greater than 500. As we see all distributors are receiving patrols on every next cycle.List all distributors who have this difference, along with the year and the difference which they have in that year.
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/petrol4thquery.JPG)

1.Using the dataset list the total number of medals won by each country in swimming.
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/Olympics1stquery.JPG)


2.Display real life number of medals India won year wise.
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/olympics2ndquery.JPG)

3.Find the total number of medals each country won display the name along with total medals.
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/olympics3rdquery.JPG)

4.Find the real life number of gold medals each country won.
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/olympics4thquery.JPG)

5.Which country got medals for Shooting, year wise classification?
![](https://github.com/saikumarreddys/BDP/blob/master/ICP_4/Screenshots/olympics5thquery.JPG)


Configurations:

Methods to access HIVE through cloudera:

Method 1

    Open HIVE from the terminal by giving the command "hive" 

Method 2

    Launch Cloudera Manager Express using the command in terminal "/sudo/home/cloudera/cloudera-manager --Express --force"

    Open Cloudera manager from the web browser and start all the services.(Check for the green circles behind all services)


Limitations:

1.Limited subquery support.

2.Latency is generally high.

References:
1.https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html

2.https://hive.apache.org/




