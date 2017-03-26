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
<b>c.</b>Visualizations (Tensor Board): training, loss, weights etc.<hr>
<b><u>DataSet</u></b><br>Used a sub-set of CIFAR-10(10000 images)  
The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images. 
The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly-selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/cifar-10.png" width=450/><br>
<b><u>Program For CNN</u></b><br>
Convolutional Neural Networks are very similar to ordinary Neural Networks from the previous chapter: they are made up of neurons that have learnable weights and biases. Each neuron receives some inputs, performs a dot product and optionally follows it with a non-linearity. The whole network still expresses a single differentiable score function: from the raw image pixels on one end to class scores at the other. And they still have a loss function (e.g. SVM/Softmax) on the last (fully-connected) layer and all the tips/tricks we developed for learning regular Neural Networks still apply.
So what does change? ConvNet architectures make the explicit assumption that the inputs are images, which allows us to encode certain properties into the architecture. These then make the forward function more efficient to implement and vastly reduce the amount of parameters in the network.<br><br>
<b><u>Accuracy & Execution</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/9.PNG" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/10.PNG" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/11.PNG" width=650/><br>
<b><u>Graph</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/Tensorboard_Graph.JPG" width=650/><br>
<b><u> Other Tensor Board Graphs</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/2.1.png" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/3.1.png" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/4.1.png" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/5.1.png" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/6.1.png" width=650/><br>
<b><u>Task 2</u></b><br>
Develop a Web-based Application for Visual Question Answering that is relevant to your own project including the following features<br><b>a.</b>Google Conversation API<br><b>b.</b>Question answering for images<br><b>c</b>.Connect it to Clarifai API or Spark AP.<br><hr>
API.AI makes it possible for your service to receive and respond to user queries in natural language. So whether you aim to answer questions or help users to be more productive, API.AI can help you build engaging experiences.<br>
<b><u>Data Retrival</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/data_redirecting_site.JPG" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/results_on_redirecting_site.JPG" width=650/><br>
<br>
<b><u>Google Conversation</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/batman_results.JPG" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/ironman_results.JPG" width=650/><br>

