## Deep Learning Programming Assignment 2 #

Task: Implement the Text classification with CNN model with a new data set (minimum 5 classes) that was not used in class.

_This is just a brief walk-through of the objective and the code; for more details please reference the report located in the [Lab 5 folder](https://github.com/eldq5d/UMKC-490-Python/tree/master/Lab5)_

In class, we learned about Artificial Neural Networks (ANN) and why we use them. We talked about several different types of ANN including, specifically, feedforward neural networks. These are the simplest type of NN because the information is moving in only one direction from input to output; no cycles or loops are used for FNN. We zeroed in on a more specific type of FNN, the convolutional neural network (CNN), which is the topic of this assignment.

We start the code with the usual importing of libraries and files/functions:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab5/wiki%20images/Screen%20Shot%202017-11-29%20at%205.33.02%20PM.png?raw=true)


The next several steps involve loading and defining all our parameters, gone into in detail in the report found with the other files:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab5/wiki%20images/Screen%20Shot%202017-11-29%20at%205.33.21%20PM.png?raw=true)


We then take all the necessary steps to prepare the data, including loading the data, building the vocabulary, shuffling the data to make it random, and splitting the information into training and testing sets:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab5/wiki%20images/Screen%20Shot%202017-11-29%20at%205.33.38%20PM.png?raw=true)


The next part of the code I have taken out of this summary for brevity's sake, but it involves all the steps for training the model. For further information, please see the report in the folder with the other files.


After all these parts have been setup, we run the code and evaluate the outcomes of the loss and accuracy. A sample of some of the outputs from a run is shown below:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab5/wiki%20images/Screen%20Shot%202017-11-29%20at%205.40.41%20PM.png?raw=true)