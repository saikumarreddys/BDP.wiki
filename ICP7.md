ICP7:

### KeySpace Creation:
 CREATE KEYSPACE employee WITH replication = {'class':'SimpleStrategy','replication_factor':1};

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7KeyspaceCreation.JPG)

### Table Creation(employee1):

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Employee1.JPG)

CREATE TABLE employee.employee1 (employee_id int, department text, lastname text, years_with_company int, salary int, jobtitle text, hiredate date, managerId int,PRIMARY KEY (employee_id));

COPY employee1 (employee_id, department, lastname, years_with_company, salary, jobtitle,
            ... hiredate, managerId) FROM 'C:\Users\S V S K REDDY\Downloads\employee_entries.csv'
            ... WITH HEADER=True AND DELIMITER='|';

### Insertion:

 INSERT INTO employee (employee_id, department, lastname, years_with_company,hiredate,jobtitle,salary,managerid) VALUES(27,'BigData', 'Seelapureddy', 3,'2019-06-24','Developer',10000000, 1);

### Query1:

select employee_id, lastname, jobtitle, hiredate from employee1;

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Query1.JPG)

### query2:

select lastname,salary from employee1 where jobtitle='clerk' ALLOW FILTERING;

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Query2.JPG)

### Query3:

select lastname,salary from employee1;

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Query3.JPG)

### Query4:

 select lastname, salary, managerId from employee1 where salary=50000 allow filtering;

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Query4.JPG)

### Query5:

select * from department where dept_no >= 20 allow filtering;

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Query5.JPG)

### Query6:

select lastname, salary, managerId from employee1 where salary=50000 allow filtering;

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Query6.JPG)

Bonus:
2.

CREATE TABLE books (book_id int,category text,title text,number_pages int,publisher text,pub_date timestamp,author text,PRIMARY KEY(publisher, pub_date,book_id));

COPY books (book_id, category, title, author, publisher, pub_date, number_pages) FROM 'book_entries.csv' WITH HEADER=True AND DELIMITER='|';

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7BonusBooktable.JPG)

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7BonusInsertquery.JPG)

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7Bonusselectquery.JPG)

![](https://github.com/saikumarreddys/BDP/blob/master/ICP7/Screenshots/ICP7BonusUpdatequery.JPG)



Configurations:

1.Download the latest Cassandra version from Apache Cassandra website and set the environment variables.
2.Update cassandra.bat and nodetool.bat with java Home.
3.check for java version and python version(preferably 2.7).
4.open "cmd" in Administrator mode, and execute "cassandra.bat -f" under cassandra /bin folder.
5.Execute "cqlsh" and start executing the commands.

Limitations:

1.No Ad-Hoc Queries

2.No Aggregations


	