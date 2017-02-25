Task : 1

### Write a spark program for the following Machine Learning Task. 

Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained. 

### Data set :

We collected images from web , which made our classes and data set. Tried to maintain variance with each image of class to make sure that the algorithm need to learn the required pattern accurately and can potentially preform well with test cases

We used Random forests as our classifier for classification of Bow features generated from data set. Stored the model after fine tuning the hyper-parameters like depth , max leaf nodes.


### Confusion Matrix for the test data :-     

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Screenshot%20(130).png)

### Client Application using Spark API:-

Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application.

Creating a server on port 8080 , Where our classifier is located.

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Screenshot%20(111).png)

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Screenshot%20(112).png)

### Web application interaction with the server using a http request 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Screenshot%20(129).png)

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Screenshot%20(123).png)

### Google Conversion Actions

Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial.

### Creating intents 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Capture1.PNG)

### Adding Entities 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Capture2.PNG)

### Training for undesired responses

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Capture3.PNG)

### Final conversion 

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%205/documentation/Screenshot%20from%202017-02-25%2002_08_29%20(1).png)