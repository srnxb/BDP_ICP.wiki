**Overview:** 

MLlib is Apache Spark's scalable machine learning library, with APIs in Java, Scala, Python, and R.

**Problem Statement:**

1.Classification:

Datasets:

https://archive.ics.uci.edu/ml/datasets/Acute+Inflammations

https://archive.ics.uci.edu/ml/datasets/Adult

Algorithms
a.Naïve Bayes

b.Decision Tree

c.Random Forest

2.Clustering:

 Datasets:

https://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008

Algorithm

a.KMeans

3.Regression:

Datasets:

https://archive.ics.uci.edu/ml/datasets/Automobile

Algorithm

a.Linear Regression

b.Logistic Regression

**Installation Requirements:**

1.Pyspark is chosen with 2.1.0

**Task 1:**

**Classification**

**Naïve Bayes**

In machine learning we are often interested in selecting the best hypothesis (h) given data (d).
In a classification problem, our hypothesis (h) may be the class to assign for a new data instance (d).
One of the easiest ways of selecting the most probable hypothesis given the data that we have that we can use as our prior knowledge about the problem. Bayes’ Theorem provides a way that we can calculate the probability of a hypothesis given our prior knowledge. Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d)

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-31-30.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-32-10.png)