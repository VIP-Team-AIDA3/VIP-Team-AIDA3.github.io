# Mini Tutorial: R-CNN

The previous tutorial focused on the foundations of computer vision, mainly focusing on CNNs and how they processed ../../mini-tutorials/figures. CNNs saw much use in the 1990s, but were overtaken by the rise of support vector machines (SVM). The focus of this tutorial will be on the role of the SVM in computer vision, culminating in the R-CNN architecture.

## Perceptron

Before getting into how an SVM works, it's important to understand the perceptron and how an SVM builds on top of it.

We first take an input vector of points $x = (x_1 \dots x_n)$, multiply by a weight vector $w$, add a bias $b$, and pass the result through a step function:

$$\hat{y} = sign (b + \sum_{i = 1}^n w_i x_i)$$

Another way to think of this output is to imagine $w^T x + b = 0$ as a hyperplane in $\mathbb{R}^n$, with everything on one side classified as one class and everything on the other side as the other class. Whenever a point is incorrectly classified (on the wrong side of the hyperplane), we can update our parameters:

$$w \leftarrow w + \eta (y - \hat{y}) x$$

$$b \leftarrow b + \eta (y - \hat{y})$$

where $\eta$ is the learning rate and $y \in \{-1, 1\}$ is the true label.

![](../../mini-tutorials/figures/perceptron.png)

Because a perceptron returns any hyperplane that separates the data, it can be variable to change based on the order in which the input vectors are passed in. Two fully trained perceptrons can be trained on the same data but result in two different hyperplanes, which hurts reproducibility.

The algorithm also assumes that the data is linearly separable, since in $\mathbb{R}^n$ the hyperplane will be flat. This is solved using the kernel trick, which will be discussed later.

 Finally, the output of a perceptron is either -1 or 1 with no indication of confidence, meaning a point one unit away from the boundary and a point a hundred units away both get the same score.

## Support vector machines

 An SVM is similar to a perceptron, but instead of accepting any such separating hyperplane, it picks the one that leaves the widest possible margin ($\gamma$) between the classes. With labels $y_i \in \{-1, +1\}$, the distance from the hyperplane $w^T x + b = 0$ to the nearest training points is $1/\Vert w \Vert$. As such, the margin can be represented as:

$$\gamma = \frac{2}{\Vert w \Vert}$$

Maximizing the margin is therefore the same as minimizing $\frac{1}{2} \Vert w \Vert^2$ subject to the constraint that every point is classified correctly with a buffer of at least 1:

$$y_i (w^T x_i + b) \geq 1, \forall i$$

The points closest to the hyperplane itself, which are the ones that define the margin, are the ones that influence the solution the most. These are denoted as the *support vectors*. The rest of the dataset does not have as much influence over the resulting hyperplane.

![](../../mini-tutorials/figures/svm_margin.png)

## Kernel Trick

Both traditional SVMs and perceptrons make the assumption that the data is linearly separable by a flat hyperplane. However, in the case of non-linear data, such as shown in the figure below, it is not possible to divide the two classes via a linear function.

The kernel trick maps the data into a higher-dimensional feature space $\phi(x)$, allowing the data to now be linearly separable without ever computing $\phi$ explicitly. When the SVM objective is rewritten in its dual form, everything the classifier needs are inner products between feature-space points, and those can be replaced by a kernel function $K(x, x') = \langle \phi(x), \phi(x') \rangle$:

$$f(x) = \sum_i \alpha_i y_i K(x_i, x) + b$$

where $\alpha_i > 0$ only for support vectors.

The RBF (radial basis function) kernel is

$$K(x, x') = e^{-\gamma \Vert x - x' \Vert^2}$$

Think of this as an infinite-dimensional feature space. The interaction between two points depends only on the distance between them, so nearby points behave similarly and far-apart points barely influence each other. The $\gamma$ sets the length scale, where small $\gamma$ gives a smoother boundary.

![Notice how the data is non-linearly separable. The data must first be extended to a higher dimension based on the RBF kernel, allowing it to be separable.](../../mini-tutorials/figures/kernel_trick_idea.svg)

## SVMs in computer vision

 Object classification in the 2000s devolved into computing a descriptor of the image via SIFT or HOG, packing it into a fixed-length vector, and training a linear SVM to say whether that vector represents a certain object or not. This method essentially turned image detection into classification over thousands of sliding windows at several scales and aspect ratios.

The main drawback is that feature extractors such as HOG and SIFT describe edges and local patterns and are not trainable, unable to adapt to specific data. This means that whatever the SVM can recognize is limited to what those descriptors can see, resulting in significant image loss.

## R-CNN

R-CNN, introduced in 2014, keeps the structure of the previous SVM based classifiers by first extracting features, converting said features into a feature vector, then running that vector through an SVM. The difference comes through the use of CNNs to extract features, rather than a non-trainable technique like SIFT or HOG.

![](../../mini-tutorials/figures/rcnn_pipeline.png)

### Segmentation search

We start by segmenting the image into several hundred small regions using the fast graph-based segmentation method mentioned in Felzenszwalb and Huttenlocher (2004). The image is modeled as an undirected graph $G = (V, E)$, with every pixel as a vertex, edges connecting neighbouring pixels, and the weight of an edge measuring how dissimilar the two pixels it connects are. A higher edge weight means that two pixels have more difference (such as in their color difference) and their probability of being merged is minimal.

Define the *internal difference* of a component $C \subseteq V$ as the largest weight in the minimum spanning tree of the component. Formally,

$$Int(C) = \max_{e \in MST(C, E)} w(e)$$

Recall that the minimum spanning tree of a graph is a subset of the edges s.t. the total weight is minimized while all vertices are connected. The intuition behind this difference is that a given component $C$ must require edges of weight at least $Int(C)$, since there is no permutation of the edges where all the edge weights are strictly less than $Int(C)$. Hence we can use this measure as a descriptor for the characteristics of a possible region.

For two components $C_1, C_2 \in V$, define the minimum internal difference, $MInt$, as:

$$MInt(C_1, C_2) = \min(Int(C_1) + \tau (C_1), Int(C_2) + \tau (C_2))$$

The threshold function $\tau$ controls how much the difference between two components affects the decision to merge them. This is because for small components, $Int(C)$ is not good enough of a descriptor for the local characteristics of the data. For example, if $\vert C \vert = 1$, $Int(C) = 0$ since there are no edges. Because of this, Felzenszwalb and Huttenlocher choose to make the threshold function based on the size of the component,

$$\tau(C) = \frac{k}{\vert C \vert}$$

where $k$ is some constant hyperparameter.

We now turn to the segmentation algorithm, which is very similar in structure to Kruskal's MST algorithm.

Given an input graph $G(V, E)$ with $n$ vertices and $m$ edges,

1. Sort E into $\pi = (o_1, \dots, o_m)$, by non-decreasing edge weight.

2. Create an initial segmentation $S^0$ with each $C \in S^0$ being each individual vertex, making $\vert C \vert = 1$, $Int(C) = 0, \forall C \in S^0$

3. For all $q = 1, \dots, m$ (process all edges in $\pi$):

Let $v_i, v_j$ be the vertices connected by the $q$th edge in the ordering. If $v_i, v_j$ are in two disjoint components in $S^{q - 1}$ and the edge weight is smaller than the internal difference of both of these components $MInt(C_i^{q - 1}, C_j^{q - 1})$, then merge the two components; otherwise do nothing. The idea is that by merging the two components, the minimum internal difference remains the same, meaning the two components are similar enough to be combined.

4. Return $S = S^m$

 Because sorting the edges dominates the cost, the segmentation runs in linearithmic time, $O(m \log m)$ for $m$ edges, which is quick considering that the input size is most likely small.

### Selective search

The fast grouping algorithm defined above is used to obtain the initial regions used for the hierarchical grouping algorithm for R-CNN. Selective search is another bottom-up algorithm, in which regions are merged based only on the highest similarity they have to a neighboring region and nothing else. We return all bounding boxes calculated during every iteration of this algorithm, as they all represent candidate object/feature locations and provide lots of variety (different sizes, shapes, aspect ratios) for when the boxes are processed by a CNN.

![](../../mini-tutorials/figures/selective_search_algorithm.png)

The similarity $s(r_i, r_j)$ is calculated using a combination of four measures:

**$s_{color}$**: this measures color similarity. Start by obtaining color histograms for each color channel. The paper found that using $25$ bins for each color channel worked well, resulting in a color histogram $C_i = \{c_i^1, \cdots, c_i^n\}$ for each region $r_i$ with dimensionality $n = 75$, since there are three color channels. The histograms are then normalized then checked for similarity using their intersection:

$$s_{color} (r_i, r_j) = \sum_{k = 1}^n min(c_i^k, c_j^k)$$

**$s_{texture} (r_i, r_j)$**: measures texture similarity. A SIFT-like approach is utilized, in which Gaussian derivatives are taken in 8 orientations using $\sigma = 1$, each of which has 3 color channels. Similar to the previous measure, a histogram is extracted using a bin size of 10, resulting in a texture histogram $T_i = \{t_i^1, \cdots, t_i^n}$ for each region with dimensionality $n = 240$. The similarity is checked using their intersection:

$$s_{texture} (r_i, r_j) = \sum_{k = 1}^n min(t_i^k, t_j^k)$$

**$s_{size} (r_i, r_j)$**: this encourages small regions to merge early. This is desirable as it ensures that object locations at all scales are created at all parts of the image. $s_{size} (r_i, r_j)$ is defined as:

$$s_{size} (r_i, r_j) = 1 - \frac{size(r_i) + size(r_j)}{size(image)}$$

The bigger the two regions, the smaller this metric becomes. This might prevent, for example, a single region from merging with the other regions one by one, yielding all the scales only at the location of this growing region and nowhere else.

**$s_{fill} (r_i, r_j)$**: measures how well the two regions fit into each other. If $r_i$ is located within $r_j$ it makes logical sense to merge the two regions as subsequent merges will create a "hole" within the bounding box region.

Define $BB_{ij}$ as the bounding box around both $r_i$ and $r_j$. Now $s_{fill}$ simply measures how well the two regions fill the bounding box:

$$s_{fill} (r_i, r_j) = 1 - \frac{size(BB_{ij}) - size(r_i) - size(r_j)}{size(im)}$$

We divide by $size(im)$ in order to remain consistent with $s_{size}$.

The final similarity score is a combination of the above four measures:

$$s_{fill}(r_i, r_j) = a_1 s_{color}(r_i, r_j) + a_2 s_{texture} (r_i, r_j) + a_3 s_{size}(r_i, r_j) + a_4 s_{fill}(r_i, r_j)$$

where $a_i \in \{0, 1\}$ denotes whether that specific similarity measure is used or not.

### Feature extraction

Selective search is run on the image to get around 2000 region proposals that might contain an object. These regions are then fed into a large convolutional neural network that extracts a fixed-length feature vector for each region.


![](../../mini-tutorials/figures/cnn_architecture.png)

The architecture itself, now known as the famous "AlexNet" architecture, is pre-trained on the ImageNet classification task with SGD. The net contains eight layers, the first 5 being convolution and the remaining three being fully connected dense neural nets. The model itself was trained using the GTX 580, which only contained 3GB of memory. As a result, this architecture was designed for GPU parallelization, with the GPUs only communicating during certain layers. This allows for precise control on how much compute to utilize for this specific model.

For the R-CNN architecture, AlexNet was further trained on warped region proposals that selective search might return. The input for each region proposal is warped to a $227 \times 227$ RGB image, with the output being a $4096$ dimensional feature vector for each region.

### Classification

For each class, each extracted feature vector is scored using the SVM specifically trained for that class. Given all the scored regions in an image, NMS is applied (for each class independently), which rejects a region if it has an IoU with a higher scoring region exceeding some threshold.

When training a binary classifier to detect a specific class, it's clear that an image region tightly enclosing that specific feature should be a positive example, and a background region a negative one. For creating training labels, an IoU overlap threshold is defined to determine whether or not a region is positive or negative. The fine-tuned hyperparameter was found to be $IoU = 0.3$ when comparing the true label to a proposed region box.

### Time complexity

The individual components of R-CNN are not expensive in themselves. It's simply that the majority of the cost comes from running them over and over. For example, each individual region proposal is run through the AlexNet architecture and converted into a feature vector, and each individual feature vector is then run through *all* the SVMs corresponding to each class. Then, for each individual class, NMS is then run to reduce overlap, which is $O(n log n)$. These all compound up to add significantly more time. The YOLO architecture improves on this by converting the formation of bounding boxes to be a regression problem, which will be the focus of the next tutorial.

## References

Girshick, R., Donahue, J., Darrell, T., & Malik, J. (2014). Rich feature hierarchies for accurate object detection and semantic segmentation. arXiv. https://arxiv.org/abs/1311.2524

Cortes, C., & Vapnik, V. (1995). Support-vector networks. Machine Learning, 20, 273–297.

Uijlings, J. R. R., van de Sande, K. E. A., Gevers, T., & Smeulders, A. W. M. (2013). Selective search for object recognition. International Journal of Computer Vision, 104(2), 154–171. https://doi.org/10.1007/s11263-013-0620-5

Felzenszwalb, P. F., & Huttenlocher, D. P. (2004). Efficient graph-based image segmentation. International Journal of Computer Vision, 59(2), 167–181. https://cs.brown.edu/people/pfelzens/papers/seg-ijcv.pdf

Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). ImageNet classification with deep convolutional neural networks. Advances in Neural Information Processing Systems, 25 (NIPS 2012). https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html
