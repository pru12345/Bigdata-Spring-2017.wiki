student name : suggala prudhvi sai 

class id : 37 

***
Data set :Used a sub-set of CIFAR-10(10000 images)  

The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images. 

The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly-selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class. 


***
![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_019.png)

***
parsing data 




_`data_path = "/home/prudhvi/Desktop/source/MNIST_SOFTMAX/data_new/CIFAR-10/data_batch_1"`_

_`fo = open(data_path, 'rb')`_

_`fo.seek(0)`_

_`dict_ = (pickle.load(fo,encoding='bytes'))`_

_`l=np.array(dict_[b'labels'])`_

_`d=np.array(dict_[b'data'])`_

_`fo.close()`_

_`trX,tstX,trY,tstY = train_test_split(d,l , test_size=0.33, random_state=42)`_

_`target=np.zeros((6700,10))`_

_`for i in range(0,len(target)-1):`_

  _`x=trY[i]`_

  _`target[i-1][x]=1`_



Results seen in Tensor Board 

Graph Model

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_011.png)

Weights Visualization 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_010.png)

Bias visualization 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_012.png)

Cross entropy 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_013.png)

Max Weight 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_014.png)

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Selection_016.png)

Android app (Stereo vision video viewer)

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Screenshot_20170315-205302.png)

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%208/documentation/Screenshot_20170316-232527.png)
