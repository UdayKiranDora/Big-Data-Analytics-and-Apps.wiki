### Name:Uday Kiran Dora
### Class Id:35
# Assignment 6
## Question:
Write a spark program for the following Machine Learning Task. Create your own dataset for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.

Sceenshots:

This is the confusion matrix output obtained when we implemented two classification algorithms. The result we got is same for both decision trees and random forests as it is a small dataset but we can see the variation if we perform for larger datsets because random forests exhibit all possible solutions for a given problem set where as in contrast decision tree gives out the optimal solution.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%206/Documentation/uuu.PNG?raw=true)

The image detection and classification is done and you can see that the detected objects are highlighted using a red polygon. The small pink dots stick on the object and move along with the object i.e. they recognize not only the object but also it's movement in the environment.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%206/Documentation/1.PNG?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%206/Documentation/2.PNG?raw=true)

Below you can see the output images of both Spark and Clarifai API. In the first image as you can see the Spark API recognizes the image and highlights the object zone. Apart from that it also classifies the image correctly by giving out annotations about with it along with its confidence values given respectively for every annotation.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%206/Documentation/3.jpg?raw=true)

These are the output images of Clarifai API. Here we upload a photo from gallery or take a photo form camera and then perform image analysis and classifications using Clarifai API to give annotations and based on the highest confidence value we can estimate what the image is about.
 
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%206/Documentation/4.jpeg?raw=true)
![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%206/Documentation/5.jpeg?raw=true)
