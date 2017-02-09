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
### Question 1
The below is the solution for the first problem. Here we solve it by using linear regression. The input for the linear regression is a set of the chimp we are dealing with and its location. So the first of the set identifies which chimp it is and what it is doing, as we have 6 chimpanzees the first of the set goes from 1-6 and each of the chimps activities is represented by a decimal point after the chimp's id each represented by a number. 

1- The chimp is resting.
2- The chimp is eating.
3- The chimp is fighting.
4- The chimp is interacting with other chimps.
5- The chimp is aggressive.

so 1.1 means Chimp1 is resting, 1.2 means Chimp1 is eating and so on. 

The second of the set is data of the location of the chimp, so where the activity is being performed. this can help us predict the behavior of the chimpanzees.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/d.PNG?raw=true)
We can see that the training error for the problem is a bit higher than that of its test which is okay. 

Next, we look at the method of K- means method the k means method uses clustering concept to cluster together data that is similar to each other here we use 2 clusters to classify them. The format of the data here is similar to that of earlier used format. it can be seen that the data is clustered into 2 clusters.
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/c.PNG?raw=true)

***
### question 2

Now we come to the point of video Annotations. The program for the video annotations works in this way. 

### step1: The input video is split into frames, each and every frame is extracted from the video, of which a few key frames are chosen to be annotated. These key frames may change from scenes to scene and such.

Below are the frames generated from the video. 
![](https://github.com/UdayKiranDora/ASE-FINAL-PROJECT/blob/master/documentation/j.PNG?raw=true)

And these are the main frames. 
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%201/Capturej.PNG?raw=true)

These selected frames known as mainframes are annotated for summarization.
These are the annotated main frame images
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/1.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/2.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/3.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/4.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/5.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/6.PNG?raw=true)

Along with the annotations are the confidence rates of the particular annotation
![](https://github.com/UdayKiranDora/ASEa/blob/master/kj.PNG?raw=true)

If the main frame selection is done a bit more leniently then this is how the output will look.
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture.PNG?raw=true)

## Summarization

Let us summarize the video based on the confidence intervals of each main frame.

The video is set in an **underwater** location in the **ocean** filled with  **fish**, **coral reefs** and other ** exotic marine wildlife**. The **aquatic** life and **ecosystem** filled with **colours** prevails with **no persons** around. The **light** from above perforates the **saltwater sea** shining upon the **beautiful deep diving** sealife. A place perfect for travel in **vacation** for **snorkeling, scuba diving** or a trip in **submarine**
***

Here is an another example
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture3.PNG?raw=true)

An interesting point to be noted is that the annotations can vary for different images and the placement of these annotations could be different as well.
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture4.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%203/Documentation/Capture5.PNG?raw=true)
