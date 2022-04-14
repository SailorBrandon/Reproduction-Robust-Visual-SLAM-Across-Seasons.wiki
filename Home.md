Authors: Shaohang Han(5448557, x.han-5@student.tudelft.nl); Xianzhong Liu(5500559, X.liu-56@student.tudelft.nl); Ranbao Deng(5460069, R.Deng@student.tudelft.nl)

This blog introduces the reproduction of the paper Robust Visual SLAM Across Seasons.

# Introduction

From wikipedia, Simultaneous localization and mapping (SLAM) is defined as a problem of constructing or updating a map of an unknown environment while simultaneously keeping track of an agent's location within it. If this process mainly depends on vision data, it is called Visual SLAM or Vision-based SLAM.

Normally, Visual Odometry (VO) is used for recovering the map and camera path. Then, when loop-closure is detected, i.e. when a previously mapped region is recognized, the algorithm will optimize the constructed map. Then drifts could be reduced and more consistent map could be derived. As a result, identifying the same place is important for SLAM loop closure. Going deeper, this identification is done by sequential image matching. 

In this paper, the authors focus on matching images taken accross seasons. Over long periods of time, the environment can experience considerable variations, making the matching task challenging. This leads to the main contributions of this paper:
1. A novel image feature descriptor based on deep CNN is built.
2. Sequential image matching is achieved using by forming a minimum flow problem.


# Image matching

## Feature descriptor

### Deep convolutional neural networks (DCNNs)
DCNNs are gradually gaining popularity. They learn from labeled training samples, then give predictions for classification and regression tasks. The word "deep" normally refers to many layered neural network architectures. Taken the output from middle layers, DCNNs are able to extract features from various modal data, such as image, text, etc. In this work, both GoogLeNet and AlexNet are tested. As the GoogLeNet has better performance than AlexNet, we finally use GoogLeNet as our feature extractor. 

#### GoogLeNet
GoogLeNet, the 2014 ImageNet Challenger winner, is a 27 layered DCNNs, consisting 9 repeated inception blocks. Its detailed information is shown in the table below.

![Generated graph](https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/table_googlenet.png)

GoogLeNet combines different sized kernels by introducing the Inception blocks, which contains four parallel paths, as depicted in the figure below. In this block, 1 by 1, 3 by 3 and 5 by 5 kernels are used to extract different spatial sized information. The 1 by 1 Conv layers are also used for reducing the number of features. Then, the output of each paths are concatenated as the module's output. The hyperparameters to be tuned are the number of output channels per layer. Our reproduction takes advantage of the GoogLenet trained on Places205 dataset, as we need to match images of places accross seasons. The pretrained model we used can be found [here](https://github.com/ProGamerGov/pytorch-places). In particular, we took out the output of the first Inception block as the image features, following the manner in the original paper. This was done by `register_forward_hook` method provided by PyTorch layer object. This allowed us to take the output of a middle layer.

<img src="https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/inceptor.png" width="500" height="300" />

#### AlexNet
AlexNet is the 2012 ImageNet winner, utilizing GPUs to train the model in parallel. It has five convolutional layers and three fully-connected layers. The model architecture is shown below. The figure is taken from the original paper [3].

![AlexNet](https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/alexnet.png)

AlexNet uses ReLU instead of tanh activation function. This lead to a shorter training time and lower error. In our reproduction, the [AlexNet model](https://pypi.org/project/alexnet-pytorch/) pretrained on ImageNet dataset is used. Since the pretrained model provides API for feature extraction, we applied it to take the input to the fully connected layer as the features.



### Histogram of oriented gradients (HOGs)
As a comparison, HOG feature descriptor was also implemented.
The histogram of oriented gradients (HOG) is a feature descriptor used in computer vision and image processing for the purpose of object detection. The technique counts occurrences of gradient orientation in localized portions of an image[2].

<img src="https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/hog_example.png" width="500" height="500" />

HOG describes a region by accumulating the gradient regardless to its location. As soon as the same subject appears in the same cell, it is likely that
its descriptor is similar when the subject is seen from two similar viewpoints. Moreover, the usage of HOG enables matching under a range of different viewpoints and image conditions (Dalal and Triggs 2005).

We choose to compute the descriptor on a cell grid of 32x32 pixels over the full image of size 1024x768.

## Similarity comparison
Similarity between images in database and query sequence is computed. The similarity matrix has a size of Q by D. The similarity between two extracted features is measured with <a href="https://pytorch.org/docs/stable/generated/torch.nn.CosineSimilarity.html#cosinesimilarity" target="_blank">cosine similarity</a>. Here is a visualization of a 10 by 10 similarity matrix, where brighter color indicates higher similarity between the query and data image.

![sim_mat_example](https://user-images.githubusercontent.com/92763592/160414491-deb94918-6d52-4cec-af16-8d8fe90b0469.png)

# Sequential matching
- Minimum flow problem is formed according to the derived similarity matrix. 
- Sequence of best-matching images are obtained by solving the minimum flow problem.

After having found a similarity matrix including every query images' similarity with respect to database, a rough matching could be done with the highest similarity.
However, in this work, a major contribution is to use a flow network to deal with the image matching, which would have more robustness and better results. The network structure is as shown below, where there exists hidden nodes expressing "not matching" and nodes expressing "catching". The edges between them allow different forms of connection, allowing a possible flow for the optimal result.

<img src="https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/data_net.png" width=450 length=300>

The details of this flow networks could also be seen in their previous work (Robust Visual Robot Localization Across Seasons Using Network Flows). We follow the exact same procedures in building the network in Python via a package called networkx. After the Directed Acyclic Graph (DAG) is formed (as can be shown in below, and example where when 10 query images and database images are loaded), we can use the traditional solver for minimum flow problem to find top N matches, we take N as 5 to be consistent with the paper. It is also suggested in the paper that, instead of using the traditional solver like Dijkstra or Bellman-ford, using topological sorting would have less time complexity O(|X| + |E|), where X are the number of nodes and E are the number of edges.

<img src="https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/graph_visulization.png" width=400 length=400>

The final match could thus be given as the answer to the minimum cost flow problem. Evaluation could be done by considering "nearby" images as true positives.

# Results
## Minimum flow diagram

The results of reproducing Figure 3 in [1], which is the main product of this article is shown below. The first row is the global best matching result via similarity matrix, and the second row is the respective similarity matrix applied with the minimum flow network, where the blue dots means that queries are matched, and red means the "unmatches" (no corresponding data image is found for this query), giving a more sequentially ranged and better matching. The visualization of the matching could be seen in the next paragraph.

![Results](https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/results.png)

We intentionally added the first 20 images as images that should be matched and the rest images should be unmatched. For comparison, we added a figure illustrating how a correctly matched sequence looks like. The plot uses the ground truth label as matching result, just for illustration. The ground truth of the database and query images match is shown below.

![Ground truth](https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/ground_truth.png)

The matching visualization of the method is shown below. Where the left column is the query image, and the right column is the matched database image. As can be shown, the method proves to have a good result.

![Matches](https://github.com/SailorBrandon/Reproduction-Robust-Visual-SLAM-Across-Seasons/blob/main/images_wiki/matches.png)

## ROC curve

Besides the required reproduction result, we also explore further by trying to reproduce Figure 4 in [1], the ROC curve plot.

For Figure 4 in [1], we did not successfully reproduce the original ROC curve. The main reason is that the threshold is not specified in the original paper. Nevertheless, we speculated two variables as the possible threshold for the ROC curve and tried them. We clarify our motivation and show the results in the following part. 

In some classification tasks, the classifier produces probabilities and we could use a varying threshold on probability to change whether the a result is positive or negative. With such a varying threshold, we could change the number of predicted positive and negative results. Thus a ROC curve can be drawn. However, after applying the minimum cost flow problem, fixed matching result is obtained directly without any probabilities produced. Therefore, it is hard for us to define a varying threshold. But we do have two speculations.

First, we speculate the difference of location in matched images can be regarded as a threshold. From [1],  the retrieved locations within ±3 frames of the query location are considered to be true matches. Hence, if we vary this parameter as a threshold, the number of true predictions and false predictions would change hence a ROC curve can be drawn. Using the difference of query and data location is also supported by another paper [5] dealing with SLAM. But the ROC curve drawn is not ideal. Most points on the curve overlapped because the label difference of most matched image pairs are within 1 frame. In the extreme case, we only have two different points on the curve.

![output1](https://user-images.githubusercontent.com/92763592/163482005-b0327cfa-7f15-453b-88c2-0efedc5de084.png)

The other threshold we use is the matching score calculated by cosine similarity. If the cosine similarity between a pair of matched image is higher than the threshold, then we can regard them as true matches. This variable also changes the number of true predictions and false predictions. But the resulted shape of ROC curve is not the same as in Figure 4 in [1], indicating this method is also somehow problematic.

![output](https://user-images.githubusercontent.com/92763592/163482062-b9810cc4-f930-491d-b951-d22828847fee.png)


# Reference
[1] Naseer, Tayyab, et al. "Robust visual SLAM across seasons." 2015 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS). IEEE, 2015.

[2] Wikipedia contributors. (2021, December 23). Histogram of oriented gradients. In Wikipedia, The Free Encyclopedia. Retrieved 11:17, March 28, 2022, from https://en.wikipedia.org/w/index.php?title=Histogram_of_oriented_gradients&oldid=1061755058

[3] Krizhevsky, Alex, Ilya Sutskever, and Geoffrey E. Hinton. "Imagenet classification with deep convolutional neural networks." Advances in neural information processing systems 25 (2012).

[4] Szegedy, Christian, et al. "Going deeper with convolutions." Proceedings of the IEEE conference on computer vision and pattern recognition. 2015.

[5] P. Yin, Y. He, L. Xu, Y. Peng, J. Han and W. Xu, "Synchronous Adversarial Feature Learning for LiDAR based Loop Closure Detection," 2018 Annual American Control Conference (ACC), 2018, pp. 234-239, doi: 10.23919/ACC.2018.8431776.

# Contribution

Shaohang Han: Image matching, AlexNet, GoogleNet and corresponding similarity matrix reproduction, some visualizations and tests in the code. Also related parts in the blog.

Xianzhong Liu: Image matching, HoG and corresponding similarity matrix reproduction, evaluations and analysis, some visualizations and tests in the code. Also related parts in the blog.

Ranbao Deng: Sequentially matching (minimum flow network) reproduction, some visualizations and tests in the code. Also related parts in the blog.