**Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained.**

**Data set : **

We collected images from web , which made our class and data set. Tried to maintain variance with each image of class to make sure that the algorithm need to learn the required pattern accurately and can potentially preform well with test cases. 

Data set :- [6 classes, each contain 6 instances]

Some test cases classes of data set 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%204/Screenshots/train3.png)


**The classification problem :   ** 

This problem deals with the identification of a query image to which class it belongs to. Image classification problem that we considered have a problem of high dimensionality problem , Example average dimension of image have 540*600 px .As a solution for the curse of dimensinality we used SIFT transform to collect keypoint and their description of images. This reduces the dimensionality from 540*600 to n*128 .



We then further reduced number of descriptors using a simple kmeans aggrigation . We see a lot of similar disruptions found between intra class images. This set of clusters become our code-book for BOW aggrigation 

**Bag of words Aggregation algorithm **

Vocabulary - centers from kmeans 
This gradually decrease the dimensinality to 1*n clusters , This is how we reduced our image a single row data.

We extracted our features from our data set , here come the role of the classifier which make decision boundaries , in the feature space.

**Classifier used** :- Random forests

They operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes or mean prediction of the individual trees.

We have the space to tune our system by 

1)changing clusters at the kmeans in the formation of vocabulary , number of iterations.
2)Depth of random forests, number of iterations.  

I had done with the three different number of clusters kmeans , Which results in below confusion matrices 

Number of clusters :-100

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%204/Screenshots/kmeans100output.png) 

Number of clusters :-300

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%204/Screenshots/kmeans300output.png)

Number of clusters :-900

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%204/Screenshots/kmeans900.png)

By the above results 300 clusters would the best solution with less miss classification results , we can further improve it by changing from (250-350) 

**Performance of system : 0.45 (approximate)**

 