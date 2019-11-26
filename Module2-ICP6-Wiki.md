**Problem Statement**

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2.Triangle Count

3.Find Shortest Paths w.r.t. Landmarks

4.Apply Page Rank algorithm on the dataset.

5.Save graphs generated to a file.

**Requirements**

1.Install Intellij

2.Install Spark

3.Install Graph Frames packages

**Task**

1.Import the dataset as a csv file and create dataframes directly on import than create graph out of the data frame created.

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-36-16.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-37-05.png)

2.Triangle Count

i.every vertices would be listed for neighbor vertices based on connected edges.

ii.loop through each of the neighbor vertices and find its neighbor vertex.

iii.find the intersection between vertex from step1 and vertex from step2, that should give connected triangles outputs.

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-39-10.png)

3.Find Shortest Paths w.r.t. Landmarks

i.shortest path algorithms are usually greedy in nature. at the first step calculate the distance between current node to next node.

ii.move the pointer with weight added to all neighbor nodes. keep doing the same until the result node is arrived.

iii.having sum of values between all nodes, we should be able to find out shortest of all paths until the last node is met.

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-39-41.png)

4.Apply Page Rank algorithm on the dataset.

Algorithm:

i.Initialize each page’s rank to 1.0.

ii.On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to).

iii.Set each page’s rank to 0.15 + 0.85 * contributionsReceived. *The last two steps repeat for several iterations, during which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations.

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-40-18.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-40-29.png)

5.Save graphs generated to a file.

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-22.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-36.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-43.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-48.png)

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-42-08.png)

**Limitations**

Faced Errors while trying filters on triangle count

**References**

•https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#label-propagation

•https://spark.apache.org/docs/latest/graphx-programming-guide.html

•http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

•https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala/

•https://www.edureka.co/blog/spark-graphx/

•https://graphframes.github.io/user-guide.html

•https://databricks.com/blog/2016/03/03/introducing-graphframes.html


