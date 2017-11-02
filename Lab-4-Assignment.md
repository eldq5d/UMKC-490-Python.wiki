## Deep Learning Programming Assignment 1 #

Task: Implement Logistic regression with a data set that was not used in class

_This is just a brief walk-through of the objective and the code; for more details please reference the report located in the [Lab 4 folder](https://github.com/eldq5d/UMKC-490-Python/tree/master/Lab4)_

We covered linear regression in class and were asked to do logistic on our in this exercise. My partner and I chose to use the MNIST (Mixed National Institute of Standards and Technology) dataset (hosted on [Yann LeCun's website](http://yann.lecun.com/exdb/mnist/)) and implement softmax (mulitnomial logistic) regression on the data.

Below is a snippet of the data from MNIST:
![MNIST snippet](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab4/Wiki%20images/Screen%20Shot%202017-11-01%20at%207.06.41%20PM.png?raw=true)


As you can see, the data consists of images of handwritten digits. The model is implemented in order to identify the digits digitally just by examining the image.

Here is an image of the code:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab4/Wiki%20images/Screen%20Shot%202017-11-01%20at%209.33.10%20PM.png?raw=true)

We also included an accuracy check to determine how well our model could predict the correct digit:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab4/Wiki%20images/Screen%20Shot%202017-11-01%20at%209.33.33%20PM.png?raw=true)

When we run the code, we get an accuracy of about 92%, which is not great. 
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab4/Wiki%20images/Screen%20Shot%202017-11-01%20at%209.34.04%20PM.png?raw=true)

For a simplistic model and beginners in Machine Learning, this was an excellent exercise to immerse us in the topics and ideas we will be focusing on throughout our TensorFlow usage.