This blog introduces the reproduction of the paper Robust Visual SLAM Across Seasons.

# Introduction

From wikipedia, Simultaneous localization and mapping (SLAM) is defined as a problem of constructing or updating a map of an unknown environment while simultaneously keeping track of an agent's location within it. If this process mainly depends on vision data, it is called Visual SLAM or Vision-based SLAM.

Normally, Visual Odometry (VO) is used for recovering the map and camera path. Then, when loop-closure is detected, i.e. when a previously mapped region is recognized, the algorithm will optimize the constructed map. Then drifts could be reduced and more consistent map could be derived. As a result, identifying the same place is important for SLAM loop closure. Going deeper, this identification is done by sequential image matching. 

In this paper, the authors focus on matching images taken accross seasons. Over long periods of time, the environment can experience considerable variations, making the matching task challenging. This leads to the main contributions of this paper:
1. A novel image feature descriptor based on deep CNN is built.
2. Sequential image matching is achieved using by forming a minimum flow problem.


# Image-feature-descriptor
- Middle layer output of GoogLenet is used as a descriptor.
- Similarity matrix is built by comparing the query set and data set.
- As a comparison, HOG feature descriptor was also implemented.

# Sequential image matching using minimum flow problem
- Minimum flow problem is formed according to the derived similarity matrix. 
- Sequence of best-matching images are obtained by solving the minimum flow problem.

After having found a similarity matrix including every query images' similarity with respect to database, a rough matching could be done with the highest similarity.

However, in this work, a major contribution is to use a flow network to deal with the image matching, which would have more robustness and better results. The details of this flow networks could be seen in their previous work (Robust Visual Robot Localization Across Seasons Using Network Flows). We follow the exact same procedures in building the network in Python via a package called networkx. After the Directed Acyclic Graph (DAG) is formed (as can be shown in below), we can use the traditional solver for minimum flow problem to find top N matches, we take N as 5 to be consistent with the paper. It is also suggested in the paper that, instead of using the traditional solver like Dijkstra or Bellman-ford, using topological sorting would have less time complexity O(|X| + |E|), where X are the number of nodes and E are the number of edges.

![Generated graph](https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/image_matching/graph_visulization.png)

The final match could thus be given as the answer to the minimum cost flow problem. Evaluation could be done by considering "nearby" images as true positives.

# Evaluation
- ROC curve
- Minimum flow diagram

# Reference
[1] Robust Visual SLAM Across Seasons