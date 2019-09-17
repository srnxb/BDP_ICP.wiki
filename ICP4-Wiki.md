**Objective:**

To perform queries on petrol data,olympics data and movies data.


**Requirements:**

1.Virtual Box

2.Cloudera


**Procedure:**

1.Type hive in cloudera terminal.

2.Create tables for the petrol,olympics,movies data and load them in the terminal.

3.Write queries for the data and execute them on terminal.




**commands and output results:**


create table petrol (distributer_id STRING,distributer_name STRING,amt_IN STRING,amy_OUT STRING,vol_IN INT,vol_OUT INT,year INT)

> row format delimited fields terminated by ',' lines terminated by '\n'

> stored as textfile;

load data local inpath '/home/cloudera/Documents/icp4/hive/petrol.txt' into table petrol;


SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot1.PNG)



SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot2.PNG)



SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT asc limit 10;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot3.PNG)



select distributer_id,distributer_name,year from petrol where (vol_IN - vol_OUT) > 400;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot4.PNG)



create table olympic(athelete STRING,age INT,country STRING,year STRING,closing STRING,sport STRING,gold INT,silver INT,bronze INT,total INT) 

row format delimited fields terminated by ‘\t’ lines terminated by '\n'

stored as textfile;

load data local inpath '/home/cloudera/Documents/icp4/hive/olympic_data.csv' into table olympic;

select country,SUM(total) from olympic where sport = "Swimming" GROUP BY country;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot5.PNG)



select year,SUM(total) from olympic where country = "India" GROUP BY year;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot6.PNG)


 

select country,SUM(total) from olympic GROUP BY country;
 
![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot7.PNG)



select country,SUM(gold) from olympic GROUP BY country;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot8.PNG)



select country,year,SUM(total) from olympic where sport = "Shooting" GROUP BY year,country order by country;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot9.PNG)


create table movies (movie_id INT,title STRING,genres STRING)
row format delimited fields terminated by ',' lines terminated by '\n'
stored as textfile;
load data local inpath '/home/cloudera/Downloads/movies.csv' into table movies;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot10.PNG)


select movie_id,title,genres from movies where genres like '%Action%' and genres like '%Drama%';

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot13.PNG)



select movie_id from ratings where rating=5.0;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icpscreenshot11.PNG)



select movies.movie_id,avg(ratings.rating) avg_rating,movies.title from movies
JOIN ratings ON(movies.movie_id = ratings.movie_id AND movies.genres like '%Action%')
GROUP BY movies.movie_id, movies.title
order by avg_rating desc limit 11;

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icpscreenshot14.PNG)


![](https://github.com/srnxb/BDP_ICP/blob/master/ICP4/documentation/icp4screenshot15.PNG)



**References: **

A.Thusooet al. Hive: a warehousing solution over a map-reduce framework. Proceedings of VLDB09', 2009.

Hadoop 2009: http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs

Facebook Data Team: http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation

Cloudera: http://www.cloudera.com/videos/introduction_to_hivehttps://acadgild.com/blog/hive-real-life-use-cases



































