# Introduction
This blog introduces the reproduction of the paper Robust Visual SLAM Across Seasons.

Place matching is important for SLAM loop closure, while place matching is done by sequential image matching. The images are taken in different seasons. This makes the matching task challenging. 

The main contributions of this paper are as follows:
1. A novel image feature descriptor based on NN is built.
2. Sequential image matching is achieved using by forming a minimum flow problem.

# Image feature descriptor 
- Middle layer output of GoogLenet is used as a descriptor.
- Similarity matrix is built by comparing the query set and data set.

# Sequential image matching using minimum flow problem
- Minimum flow problem is formed according to the derived similarity matrix. 
- Sequence of best-matching images are obtained by solving the minimum flow problem.

# Evaluation
- ROC curve
- Minimum flow diagram