# Overview: 

MLlib is Apache Spark's scalable machine learning library, with APIs in Java, Scala, Python, and R.

# Problem Statement:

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

##Installation Requirements:

1.Pyspark is chosen with 2.1.0

# Tasks:

**Classification**

**Naïve Bayes**

In machine learning we are often interested in selecting the best hypothesis (h) given data (d).
In a classification problem, our hypothesis (h) may be the class to assign for a new data instance (d).
One of the easiest ways of selecting the most probable hypothesis given the data that we have that we can use as our prior knowledge about the problem. Bayes’ Theorem provides a way that we can calculate the probability of a hypothesis given our prior knowledge. Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d)

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-31-30.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-32-10.png)

**Decision Tree**

A decision tree is a decision support tool that uses a tree-like model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.
Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning.

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-34-46.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-35-12.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-35-18.png)

**Random Forest**

Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.[1][2] Random decision forests correct for decision trees' habit of overfitting to their training set

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Random_Forest/Screenshot%20from%202019-12-03%2012-35-48.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Random_Forest/Screenshot%20from%202019-12-03%2012-36-25.png)

**Clustering**

**k-means clustering**

k-means clustering is a method of vector quantification, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells. k-Means minimizes within-cluster variances (squared Euclidean distances), but not regular Euclidean distances, which would be the more difficult Weber problem: the mean optimizes squared errors, whereas only the geometric median minimizes Euclidean distances.

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/KMeans/Screenshot%20from%202019-12-03%2012-38-22.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/KMeans/Screenshot%20from%202019-12-03%2012-38-49.png)


**Regression**

**Linear Regression**

In statistics, linear regression is a linear approach to modeling the relationship between a scalar response (or dependent variable) and one or more explanatory variables (or independent variables). The case of one explanatory variable is called simple linear regression.

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/LinearRegression/Screenshot%20from%202019-12-03%2012-39-29.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/LinearRegression/Screenshot%20from%202019-12-03%2012-39-50.png)

**Logistic Regression**

Logistic regression is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. In regression analysis, logistic regression (or logit regression) is estimating the parameters of a logistic model (a form of binary regression)

**Code**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Logistic_Regression/Screenshot%20from%202019-12-03%2012-40-27.png)

**Results**

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Logistic_Regression/Screenshot%20from%202019-12-03%2012-40-47.png)

# Reference:

•Machine Learning Library (MLlib)Guide

http://spark.apache.org/docs/1.4.1/mllib-guide.html

•MLlib: Spark's Machine LearningLibrary

http://www.slideshare.net/jeykottalam/mllib

•Recent Developments in Spark MLlib and Beyond

http://www.slideshare.net/Hadoop_Summit

•Introduction to Machine Learning

http://www.slideshare.net/rahuldausa/introduction-to-machine-learning

