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

Apply Page Rank algorithm on the dataset.
Algorithm:
Initialize each page’s rank to 1.0.
On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to).
Set each page’s rank to 0.15 + 0.85 * contributionsReceived. *The last two steps repeat for several iterations, during which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations.



