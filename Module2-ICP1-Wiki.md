**Problem Statement**

1.Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark

 Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count).

2.Secondary sorting is used to sort the values in the reducer phase. 

  Take any input of your interest and perform secondary sorting on it.

**Requirements**

Java 8 needs to be installed on native machine.

Scala needs to be installed on Native machine.

Intellij with Scala Plugin needs to be installed.

sbt installation required.

Spark shell needs to be installed.

**Word Count**

This problem is about dealing the word count from the values from the input text file and then writing it to the output 

directory.

Algorithm:

algorithm applies transformations like flatmap and map to do the mapper part adding 1 against all the words, which then 

uses transformation as reduceByKey to further reduce and do the count. Actions would be it saves files as text.

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP1/Documentation/images/out_wordcount_Screenshot1.png)

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP1/Documentation/images/out_wordcount_Screenshot2.png)