### Name:Uday Kiran Dora
### Class Id:35
# Assignment 3
## Question:

1. Chimpanzee problem
* Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities, and interaction. Define your own datasets. 
* Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.

2.Video Annotation: Build a simple application to give the summary of a video by using Clarifai API. Using OpenImg Library to the key-frame images from the clarifai API.

***
# Description
The below is the solution for the first problem. Here we solve it by using linear regression. The input for the linear regression is a set of the chimp we are dealing with and its location. So the first of the set identifies which chimp it is and what it is doing, as we have 6 chimpanzees the first of the set goes from 1-6 and each of the chimps activities is represented by a decimal point after the chimp's id each represented by a number. 

1- The chimp is resting.
2- The chimp is eating.
3- The chimp is fighting.
4- The chimp is interacting with other chimps.
5- The chimp is aggressive.

so 1.1 means Chimp1 is resting, 1.2 means Chimp1 is eating and so on. 

The second of the set is data of the location of the chimp, so where the activity is being performed. this can help us predict the behaviour of the chimpanzees.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/d.PNG?raw=true)
We can see that the training error for the problem is a bit higher than that of its test which is okey. 

Next we look at the method of K- means method teh k means method uses clustering concept to cluster together data that is similar to each other here we use 2 clusters to classify them. The format of the data here is similar to that of earlier used format. it can be seen that the data is clustered into 2 clusters.
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/c.PNG?raw=true)

***
Now we come to the point of video Annotations. The program for the video annotations works in this way. 

#step1: The input video is split into frames.
![](https://github.com/UdayKiranDora/ASE-FINAL-PROJECT/blob/master/documentation/j.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture3.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture4.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture5.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/1.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/2.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/3.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/4.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/5.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/6.PNG?raw=true)