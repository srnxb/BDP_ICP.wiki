**Problem Statement:**

1.Use Sqoop to import and export mySQL Tables to HDFS.

2.Create Hive Tables through HQL Script, Use Sqoop to import and export tables to Relational Databases

3.Perform three queries from databases.

**Requirements:**

1.virtual box

2.cloudera

3.Java

4.Sqoop

5.MySQL

6.Open the terminal and run the queries in terminal to import/export from sqoop to hadoop or viceversa

**Procedure to Perform Tasks:** 

Queries for each part

**Task 1: **

**part 1**

**a. sqoop import from mysql to hadoop**

sudo service mysqld start

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/icp5screenshot1.PNG)

mysql -u root -pcloudera

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/icp5screenshot2.PNG)

show databases;

create database db1;

use db1;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/icp5screenshot3.PNG)

create table acad(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100), emp_salary INT, PRIMARY KEY(emp_id));

insert into acad values(1,"sanam",500000),('2,"opra",7000000),(3,"yella",9000000);

select * from acad;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/icp5screenshot4.PNG)

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table acad --m 1;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot5.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot7.PNG)


**b. sqoop export from hadoop to mysql**

hadoop fs -ls

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot8.PNG)

hadoop fs -ls acad/

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot9.PNG)

hadoop fs -cat acad/*

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot10.PNG)

mysql> create table employee2(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100), emp_salary INT, PRIMARY KEY(emp_id));

sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employee2 --export-dir acad/part-m 0000;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot11.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot12.PNG)

mysql>select * from employee2

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot13.PNG)

**Task 2: **

Perform sqoop export of a table from hive to mysql.

perform sqoop import from mysql to hive.

**a. sqoop export from hive to sql**

hive>show tables;

hive>describe emp;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot14.PNG)

mysql>create empNew(empid INT,emp_name VARCHAR(100));

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot15.PNG)

sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table empNew --export-dir /user/hive/warehouse/emp -m 1

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot16.PNG)

mysql>select * from empnew;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot17.PNG)


**b. sqoop import from sql to hive**

mysql> create table student(id INT, name VARCHAR(100), fees INT, PRIMARY KEY(id));

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot18.PNG)

mysql> insert into student values(1, "nikita", 50000),(2,"sneha",60000);

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot19.PNG)

mysql> select * from student;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot20.PNG)

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table student --m 1 --hive-import --create-hive-table --hive-table student_new

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot21.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot22.PNG)

hive> show tables;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot23.PNG)

hive> describe student_new;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot24.PNG)

hive> select * from student_new;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot25.PNG)

**Task 3: **

1.Create a table in mysql and load the data by using queries as shown below.

2.perform sqoop import query from sql to hive.

3.Perform 3 queries for wordcount, statistics and identifying pattern.

**sqoop import from sql to hive - shakespeare dataset**

mysql> create table new_txt1(text VARCHAR(1000000));

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot26.PNG)

mysql> load data local infile '/home/cloudera/Downloads/all-shakespeare.txt' into table new_txt1;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot27.PNG)

mysql> select * from new_txt1;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot28.PNG)

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table New_txt1 --m 1 --hive-import --create-hive-table --hive-table NEW_1

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot29.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot30.PNG)

hive> show tables;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot31.PNG)

hive> describe new_1;

hive> select * from new_1;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot32.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot33.PNG)

**query for wordcount ** 

hive>SELECT word, count(1) AS count FROM (SELECT explode(split(text, '\\s')) AS word FROM NEW_1) w GROUP BY word ORDER BY word;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot34.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot35.PNG)

**query for statistics**

 hive> analyze table New_1 compute statistics;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot36.PNG)

**query for pattern **

hive> select regexp_replace('KING', '1.*\\.(Farewell)$', '');

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP5/documentation/Icp5screenshot37.PNG)

**References:** 

http://sqoop.apache.org/

https://www.tutorialspoint.com/sqoop/sqoop_installation.htm

https://www.tutorialspoint.com/sqoop/index.htm

https://hortonworks.com/apache/sqoop/#section_1












