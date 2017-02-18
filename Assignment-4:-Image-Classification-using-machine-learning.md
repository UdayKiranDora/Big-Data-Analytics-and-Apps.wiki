### Name:Uday Kiran Dora
### Class Id:35
# Assignment 4
## Question:
1.Spark Programming: Write a spark program for the following Machine Learning Tasks.Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained. In  the  Wiki  Page,  include  a  brief  description  of  your  dataset  and  purpose  behind  image  classification problem

#Description
In this assignment, we perform classification by using the decision tree algorithm. We provide a set of training data
samples of various images to the algorithm. The algorithm learns using the training data samples and tries to correctly classify the test sample images into their own respective classes.

These are the image data sets that I have chosen to do the classification on. So these are the classes that images should be classified into. The algorithm is provided with two-thirds of these class images as training data sets to learn. Now, one-third of the images are given as test data input and now classification is done based on the training data set experience.


![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%204/doucumentation/Capture.PNG?raw=true)


The model predicts an eagle image correctly and classifies it into eagle class. So, the model we obtained is effective and classifying the test data successfully.


![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%204/doucumentation/2.png?raw=true)


But here again, finding a perfect model is not so easy as the classification need not always be true As we see here, test data set bulb is wrongly classified. Even though we have wrong classifications we overlook that if the overall accuracy rate is high enough to pass the model as a good one. But usually a model with highest accuracy rate with a certain threshold value is considered and is said to fit the data correctly.


![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%204/doucumentation/1.png?raw=true)


This is a sample of how a histogram is generated for the image data set. Here histograms are used to plot the data sets which have been correctly classified and also the data sets which have been wrongly classified. Just by looking at the histograms generated we can understand which class data sets have been correctly classified in the highest share and also for which class highest share of wrong classifications were made. So, histograms give us an analytical perspective of the model by graphical representation.


![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%204/doucumentation/5.png?raw=true)


Finally, in the end we have the confusion matrix and accuracy rate as the output for the model obtained. These two outputs let us know how best the model fits data and the accuracy rate of model for correctly classifying the test image data sets. Even from confusion matrix which is plotted for observed versus obtained results we can know the performance rate of model. If non diagonal elements of the matrix are zero and diagonal elements are non zero then it is a perfectly accurate model. But in practice, a somewhat similar matrix is ideal enough to classify the data correctly in most cases.


![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%201/Documentation/4.png?raw=true)

