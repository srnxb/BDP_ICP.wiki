**Problem Statement**

1.**Merge Sort Algorithm**

Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and 
then merges the two sorted halves.The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.

Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.

2.**DepthFirst Search**

Implement Depth First Search in Graph in Apache Spark.

**Requirements**

1.Java 8 needs to be installed on native machine.

2.Scala needs to be installed on Native machine.

3.Intellij with Scala Plugin needs to be installed.

4.sbt installation required.

5.Spark shell needs to be installed.

**Task 1**

**Algorithm**

Merge Sort is based on divide and conquer based algorithm's category. it basically involves on splitting array or list into smallest units possible and then sorting out from there. The below steps would be psuedocode for the same.

Step 1 − if it is only one element in the list it is already sorted, return.

Step 2 − divide the list recursively into two halves until it can no more be divided.

Step 3 − merge the smaller lists into new list in sorted order.

Hand coded algorithm was to do it different variants using functions likes sortwith, sortBy, sorted.

**Code**

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP2/Documentation/module2%20icp2screenshot1.PNG)


![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP2/Documentation/module2%20icp2output1.PNG)

**Code with input**

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP2/Documentation/module2%20icp2input1.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/Module2%20ICP2/Documentation/module2%20icp2output2.PNG)









