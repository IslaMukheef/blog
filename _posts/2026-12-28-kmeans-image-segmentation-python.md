---
layout: post
title:  "Implementing K-Means Clustering from Scratch in Python for Image Segmentation"
date:   2026-12-28
categories: [machine-learning, python]
tags: [machine-learning, k-means, clustering, image-segmentation, computer-vision, unsupervised-learning, python, numpy]
summary: Build K-Means clustering from scratch in Python with NumPy, then use it to segment an aerial image by colour and compare k = 3 with k = 8.
image: /assets/img/kmeans-segmentation/8k.png
math: true
---

## Introduction
This post will go over how clustering works and how we can use it for image segmentation. By the end of this post we will go through how we can group similar pixels in a picture using K-Means clustering.

You can follow along with the code in the [Google Colab notebook](https://colab.research.google.com/github/IslaMukheef/MachineLearning/blob/main/kmean_blog.ipynb) for this post, or [view it on GitHub](https://github.com/IslaMukheef/MachineLearning/blob/main/kmean_blog.ipynb).

## Clustering on x and y
Here we will go through how clustering works on a 2D array, and after that we will implement it on an image.

<div markdown="1" style="background:#fff; display:inline-block; padding:12px; border-radius:6px;">

![Six red points plotted on x and y axes, three on the left and three on the right](/assets/img/kmeans-segmentation/1.png)

</div>
*Figure 1: six points on the x, y plane.*

Looking at the figure, we have random points that are represented on x, y and we want to group them in a way that closer points get the same group.
We pick random points on the axes as our clusters and calculate the distance between each point and each cluster point. Every point joins the cluster point it is closest to, then we move each cluster point to the mean of the points that joined it, which gives us a new point that sits in the middle of its group. We keep repeating this until the cluster points stop moving.

<div markdown="1" style="background:#fff; display:inline-block; padding:12px; border-radius:6px;">

![The same six red points with two blue cluster points on the x axis at -3 and 2](/assets/img/kmeans-segmentation/2.png)

</div>
*Figure 2: the same points with two random cluster points (blue) at (-3, 0) and (2, 0).*

Looking at figure 2, the two blue points are randomly picked, and now we start calculating the distance for each point.
Our current points can be represented as the following:

```python
points = [(-3,1),(-3,2),(-2,1),(1,1),(2,1),(2,2)]
cluster_points = [(-3,0),(2,0)] # these points were randomly selected, they can be any random x, y
```

To measure how far a point is from a cluster point we use the **Euclidean distance**, which is the straight-line distance between two points. For a point $$p = (x_p, y_p)$$ and a cluster point $$c = (x_c, y_c)$$:

$$d(p, c) = \sqrt{(x_p - x_c)^2 + (y_p - y_c)^2}$$

For our first point $$(-3, 1)$$ and the two cluster points:

$$d\big((-3, 1), (-3, 0)\big) = \sqrt{(-3 - (-3))^2 + (1 - 0)^2} = \sqrt{0 + 1} = 1$$

$$d\big((-3, 1), (2, 0)\big) = \sqrt{(-3 - 2)^2 + (1 - 0)^2} = \sqrt{25 + 1} = \sqrt{26} \approx 5.10$$

Step by step, we take the point (-3, 1) and the first cluster point (-3, 0) and subtract them:

```text
  (-3, 1)
- (-3, 0)
= ( 0, 1)
```

If we are using NumPy arrays we can just write `points[0] - cluster_points[0]`.
Then we square each part and add them: $$0^2 + 1^2 = 1$$, and the square root of 1 is 1.0.

Now we do the same thing for the second cluster point:

```text
  (-3, 1)
- ( 2, 0)
= (-5, 1)
```

Squaring and adding gives $$25 + 1 = 26$$, and the square root of 26 is about 5.10.

So for the first point, the distance to the first cluster point is 1.0 and the distance to the second cluster point is 5.10. Doing the same for every point gives us (one row per point, one column per cluster point):

```text
[[1.         5.09901951]
 [2.         5.38516481]
 [1.41421356 4.12310563]
 [4.12310563 1.41421356]
 [5.09901951 1.        ]
 [5.38516481 2.        ]]
```

Each point joins the cluster point with the smaller distance in its row. The first three points are closest to (-3, 0) and the last three are closest to (2, 0).

Now we move each cluster point to the **mean of the points that joined it**. For a cluster $$C_j$$ with $$\lvert C_j \rvert$$ points in it:

$$\mu_j = \frac{1}{\lvert C_j \rvert} \sum_{x \in C_j} x$$

For our two clusters:

$$\mu_1 = \left(\frac{-3 - 3 - 2}{3}, \frac{1 + 2 + 1}{3}\right) = (-2.67, 1.33)$$

$$\mu_2 = \left(\frac{1 + 2 + 2}{3}, \frac{1 + 1 + 2}{3}\right) = (1.67, 1.33)$$

These are our new cluster points instead of the random ones. If we repeat the distance step with them, every point stays in the same cluster, so the cluster points won't move anymore and we are done. That is the whole K-Means algorithm: **assign, update, repeat**.

## Clustering an image
Now we can implement the exact same thing on an image to group similar pixels into clusters.
The dataset is the [VisDrone Dataset](https://docs.ultralytics.com/datasets/detect/visdrone). It has aerial images, which makes it a great way to demonstrate clustering.

We will be using only one picture. Doing the rest of the dataset would be the same with a loop, but the main goal of this article is to show how we can use clustering for image segmentation on aerial pictures.

### Loading the picture
The [notebook](https://colab.research.google.com/github/IslaMukheef/MachineLearning/blob/main/kmean_blog.ipynb) downloads the dataset using [ultralytics](https://docs.ultralytics.com/integrations/google-colab) and picks the first image. Once you have the image file you can load it like this:

```python
import numpy as np
from PIL import Image
img = np.array(Image.open("0000001_02999_d_0000005.jpg").convert("RGB")) # load the image as a numpy array
```

Now that we have our image, we can print the shape to see how many pixels we got:

```python
img.shape
```

```text
(1080, 1920, 3)
```

This is our height, width and the 3 colour channels (red, green, blue).

### Shrinking the picture
We could use the full image, but it is better to shrink it first so we have fewer pixels to work with. The way we are going to do that is with [NumPy slicing](https://www.w3schools.com/python/numpy/numpy_array_slicing.asp), which looks like `img[y_start:y_end:step, x_start:x_end:step]`.

```python
small = img[::8, ::8]
h, w = small.shape[:2]
```

If we leave start and end empty it keeps the whole range, and the 8 after them is the step, so we take every 8th pixel: 0, 8, 16... and so on.
So `small` goes from (1080, 1920, 3) to (135, 240, 3). After shrinking, we store the height and width so we can use them later to turn our results back into an image.

### Converting to LAB
Now let's convert our image from RGB to LAB.

LAB is another way to describe colours. Each pixel still has 3 numbers, so it is still a colour image, but the numbers mean different things:

- **L** is lightness, from 0 (black) to 100 (white)
- **a** goes from green (negative) to red (positive)
- **b** goes from blue (negative) to yellow (positive)

We use LAB because K-Means groups pixels by the Euclidean distance between them, and in LAB that distance is close to how different two colours actually look to us. In RGB, two colours can be far apart in numbers but look almost the same, or close in numbers but look different, which would make our clusters worse.

```python
from skimage.color import rgb2lab, lab2rgb
lab = rgb2lab(small) # https://scikit-image.org/docs/0.25.x/api/skimage.color.html#skimage.color.rgb2lab
X = lab.reshape(-1, 3) # -1 means h*w, so we get one row per pixel
X.shape
```

```text
(32400, 3)
```

Now that we turned our image into point data (32,400 points with 3 values each, instead of 6 points with 2 values), we can write our algorithm the same way we did before.

## Step 1: Initializing the centroids

```python
k = 3 # we are looking for 3 clusters
rng = np.random.default_rng(42) # random number generator, 42 is the seed
rows = rng.choice(len(X), size=k, replace=False)
centroids = X[rows]
print(centroids)
```

```text
[[     49.138     -11.899      12.083]
 [     79.423    -0.09458     -2.8542]
 [     50.973     -1.5627      3.1522]]
```

- `k = 3` is the number of clusters, which is also the number of colours our segmented image will have.
- `np.random.default_rng(42)` creates a random number generator. The 42 is the seed, so we get the same random picks every time we run the code and our results can be repeated.
- `rng.choice(len(X), size=k, replace=False)` picks 3 random row numbers between 0 and 32,399. `replace=False` makes sure we don't pick the same pixel twice, which would give us two identical centroids.
- `centroids = X[rows]` takes the L, a, b values of those 3 pixels as our starting centroids. Each row is one centroid, just like the blue points in figure 2.

## Step 2: Assigning pixels to the nearest centroid

```python
def dis_centroid(point, cent):
  differ = point-cent
  differ_sqr = differ**2
  differ_sqr = np.sum(differ_sqr)
  return np.sqrt(differ_sqr)
```

This function takes a point and a centroid and does the exact same thing we did at the start:

1. Subtract the centroid from the point
2. Square each part of the result
3. Add them together
4. Take the square root and return it

In math, this is the same Euclidean distance from before, but each pixel now has 3 values $$(L, a, b)$$ instead of 2 $$(x, y)$$. For a pixel $$x$$ and a centroid $$\mu$$:

$$d(x, \mu) = \sqrt{(x_1 - \mu_1)^2 + (x_2 - \mu_2)^2 + (x_3 - \mu_3)^2} = \sqrt{\sum_{i=1}^{3} (x_i - \mu_i)^2}$$

Each line of the function matches one part of the equation:

- `differ = point-cent` is $$x_i - \mu_i$$
- `differ**2` is $$(x_i - \mu_i)^2$$
- `np.sum(differ_sqr)` is $$\sum_{i=1}^{3}$$
- `np.sqrt(differ_sqr)` is the $$\sqrt{\phantom{x}}$$

Then each pixel is assigned to the centroid it is closest to:

$$c(x) = \underset{j \in \{1, \dots, k\}}{\arg\min} \; d(x, \mu_j)$$

$$c(x)$$ is the cluster number the pixel gets, and $$\arg\min$$ means "the $$j$$ that gives the smallest distance", so it returns which centroid is closest, not the distance itself.

### Doing it for every pixel

```python
final_distances = np.zeros((len(X), k))
for i, point in enumerate(X):
    for j, cent in enumerate(centroids):
        final_distances[i, j] = dis_centroid(point, cent)

print(final_distances)
```

`final_distances` is a NumPy array with one row per pixel (32,400) and one column per centroid (3).
We loop through every point in X and every centroid, and store the distance between them in `final_distances`, the same as the table we made for the 6 points. The result from this loop is:

```text
[[     32.099      7.5629      23.292]
 [     30.295      10.008      20.938]
 [     42.879      8.0704      36.995]
 ...
 [     23.996      17.429      13.336]
 [     34.919      1.5042      28.081]
 [     35.621      2.3217      28.652]]
```

```python
labels = np.argmin(final_distances, axis=1)
print(labels)
```

```text
[1 1 1 ... 2 1 1]
```

`np.argmin` is the $$\arg\min$$ from the equation above. `axis=1` means it looks across each row, which holds one pixel's 3 distances, and returns the column number of the smallest one. So `labels` has one number per pixel, 0, 1 or 2, telling us which centroid that pixel belongs to. For the first pixel the smallest distance is 7.5629 in column 1, so its label is 1.

## Step 3: Updating the centroids
Now we move each centroid to the mean of the pixels assigned to it, the same as we did with the 6 points:

$$\mu_j = \frac{1}{\lvert C_j \rvert} \sum_{x \in C_j} x$$

```python
new_centroids = centroids.copy()
for j in range(k):
    members = X[labels == j]
    if len(members) > 0:
        new_centroids[j] = members.mean(axis=0)

print(new_centroids)
```

```text
[[ 39.98634 -19.7534   30.04891]
 [ 76.91936  -2.18232  -3.2719 ]
 [ 47.53607   3.00702  -1.28208]]
```

- `labels == j` gives an array of True/False, True for every pixel in cluster j.
- `X[labels == j]` uses it to keep only those pixels, so `members` is all the pixels in cluster j.
- `members.mean(axis=0)` takes the mean of each column (L, a and b separately), which gives the middle of the cluster. That's $$\frac{1}{\lvert C_j \rvert} \sum_{x \in C_j} x$$.
- `if len(members) > 0` handles a cluster that ended up with no pixels. The mean of nothing isn't a number, so we keep the old centroid instead.

You can see the centroids moved. For example, the first one went from a lightness of 49 to 40 and became more green (a went from -11.9 to -19.8), because it is collecting the tree pixels.

## Step 4: Repeating until the centroids stop moving
One round of assigning and updating isn't enough. Every time the centroids move, some pixels become closer to a different centroid, so we have to assign them again, then update again, and keep going until nothing changes. Let's put steps 2 and 3 into functions and loop them:

```python
def assign(X, centroids):
    distances = np.zeros((len(X), len(centroids)))
    for i, point in enumerate(X):
        for j, cent in enumerate(centroids):
            distances[i, j] = dis_centroid(point, cent)
    return np.argmin(distances, axis=1)


def update(X, labels, centroids):
    new_centroids = centroids.copy()
    for j in range(len(centroids)):
        members = X[labels == j]
        if len(members) > 0:
            new_centroids[j] = members.mean(axis=0)
    return new_centroids


def kmeans(X, k, max_iters=100, seed=42):
    rng = np.random.default_rng(seed)
    centroids = X[rng.choice(len(X), size=k, replace=False)]  # step 1
    for it in range(max_iters):
        labels = assign(X, centroids)                          # step 2
        new_centroids = update(X, labels, centroids)           # step 3
        if np.allclose(new_centroids, centroids):              # nothing moved, we are done
            print(f"converged after {it + 1} iterations")
            break
        centroids = new_centroids                              # step 4: go again
    return centroids, labels
```

- `assign` is step 2 and `update` is step 3, the same code as before.
- `kmeans` picks the starting centroids (step 1), then assigns and updates over and over.
- `np.allclose(new_centroids, centroids)` checks if the centroids stayed in the same place. If no pixel changed cluster, the means are the same as before, so we stop.
- `max_iters` is a safety limit so the loop can't run forever.

```python
centroids, labels = kmeans(X, k=3)
```

```text
converged after 33 iterations
```

**Optional, a faster version.** The two `for` loops in `assign` call `dis_centroid` 32,400 × k times, which takes a few seconds. NumPy can compute all the distances at once and gives exactly the same labels:

```python
def assign(X, centroids):
    distances = np.linalg.norm(X[:, None, :] - centroids[None, :, :], axis=2)
    return np.argmin(distances, axis=1)
```

`X[:, None, :]` has shape (32400, 1, 3) and `centroids[None, :, :]` has shape (1, k, 3), so subtracting them gives every pixel minus every centroid, shape (32400, k, 3). `np.linalg.norm(..., axis=2)` does the square, sum and square root over the L, a, b values, leaving a (32400, k) table of distances, the same as `final_distances`.

## Plotting the image
Now that every pixel has a cluster, we can plot them to see our result:

```python
import matplotlib.pyplot as plt

centroids, labels = kmeans(X, k=3)

fig, ax = plt.subplots(1, 3, figsize=(18, 5))
ax[0].imshow(small)
ax[1].imshow(labels.reshape(h, w), cmap="viridis")
ax[2].imshow(lab2rgb(centroids[labels].reshape(h, w, 3)))
plt.show()
```

- `ax[0]` shows the shrunk original image.
- `ax[1]` shows `labels` reshaped back to (135, 240), so each pixel shows its cluster number. The `viridis` colours are just there to tell clusters apart, they don't mean anything.
- `ax[2]` replaces every pixel with the colour of its centroid. `centroids[labels]` looks up the L, a, b values of each pixel's centroid, `reshape(h, w, 3)` turns that back into an image, and `lab2rgb` converts it from LAB back to RGB so it can be displayed.

You can see how each pixel was assigned to the cluster closest to it. We can increase k to allow more colours to be used, which can harm or benefit the result, as you can see in figure 3 and figure 4.

<div markdown="1" style="background:#fff; display:inline-block; padding:12px; border-radius:6px;">

![Aerial street image segmented with k = 3: original, cluster labels, and pixels recoloured with 3 centroid colours](/assets/img/kmeans-segmentation/3k.png)

</div>
*Figure 3: k = 3. Left: the original image. Middle: the cluster each pixel was assigned to. Right: each pixel replaced with its centroid's colour.*

<div markdown="1" style="background:#fff; display:inline-block; padding:12px; border-radius:6px;">

![The same aerial image segmented with k = 8: original, cluster labels, and pixels recoloured with 8 centroid colours](/assets/img/kmeans-segmentation/8k.png)

</div>
*Figure 4: k = 8, same layout as figure 3.*

With k = 3 the image is split into the trees (green), the bright surfaces like the road and roofs (light grey), and the darker areas like shadows and windows (dark grey). The red roof and the blue roof get swallowed into the greys because there aren't enough clusters for them.

With k = 8 the red roof, the blue roof and the blue sign get their own clusters, and the trees are split into a lighter and a darker green. It looks much closer to the original, but there is also more noise, with small specks scattered everywhere. If you only want to separate the trees from everything else, k = 3 gives a cleaner result. If you want more detail, a bigger k is better.

## Conclusion
K-Means is a simple loop: pick random centroids, assign every point to the closest one, move each centroid to the mean of its points, and repeat until nothing moves. The same code that grouped 6 points on x and y can group 32,400 pixels in an aerial image, because a pixel is just a point with 3 values instead of 2. Converting to LAB first makes the distances match how colours look to us, and the choice of k decides how much detail the segmentation keeps.

## References
- [Code for this post in Google Colab](https://colab.research.google.com/github/IslaMukheef/MachineLearning/blob/main/kmean_blog.ipynb) ([GitHub](https://github.com/IslaMukheef/MachineLearning/blob/main/kmean_blog.ipynb))
- [VisDrone Dataset (Ultralytics docs)](https://docs.ultralytics.com/datasets/detect/visdrone)
- [scikit-image: rgb2lab](https://scikit-image.org/docs/0.25.x/api/skimage.color.html#skimage.color.rgb2lab)
- [NumPy array slicing (W3Schools)](https://www.w3schools.com/python/numpy/numpy_array_slicing.asp)
