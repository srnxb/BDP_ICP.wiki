**Problem Statement**

1.Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark

 Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count).

2.Secondary sorting is used to sort the values in the reducer phase. 

  Take any input of your interest and perform secondary sorting on it.

**Requirements**

1.Java 8 needs to be installed on native machine.

2.Scala needs to be installed on Native machine.

3.Intellij with Scala Plugin needs to be installed.

4.sbt installation required.

5.Spark shell needs to be installed.

**Word Count**

This problem is about dealing the word count from the values from the input text file and then writing it to the output 
directory.

Algorithm:

algorithm applies transformations like flatmap and map to do the mapper part adding 1 against all the words, which then 

uses transformation as reduceByKey to further reduce and do the count. Actions would be it saves files as text.

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP1/Documentation/images/out_wordcount_Screenshot1.png)

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP1/Documentation/images/out_wordcount_Screenshot2.png)

**Secondary Sorting**

Algorithm:

algorithm reads the key values based values and then maps to the RDD using transformation logic map and then followed by

the usage of the list to club the values with same key and then sort them out before writing to the final output.

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP1/Documentation/images/out_secondary_Screenshot1.png)

**Limitations**

1.Scala and apache-sparkcore dependencies are tightly coupled, any miss in the version will result in downloading

dependencies error.

2.All the implementation for the ICPs are done reading the local file, not from HDFS.

**Reference Links**

https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/

https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work

https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html