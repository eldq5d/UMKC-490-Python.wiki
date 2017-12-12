## Deep Learning Programming Assignment 3 #

Task:
1. Implement the Text classification with RNNmodel with new data set which is not used in class
2. Implement the Text classification with LSTMmodel with new data set which is not used in class
3. Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models for comparison) and describe, which model is best for text classification based on your results

_This is just a brief walk-through of the objective and the code; for more details please reference the report located in the [DL ICP5 folder](https://github.com/eldq5d/UMKC-490-Python/tree/master/DL%20ICP5)_

In class, we learned about Artificial Neural Networks (ANN) and why we use them. We talked about several different types of ANN including convolutional neural networks (CNN), and most recently we discussed recurrent neural networks (RNN). Again, there are several types of RNNs but the one we focused on for this assignment utilizes the long short-term memory cell.

I will be walking through the code for the basic RNN model only, as there are only small changes between this code and the code for the LSTM model. The CNN model can be found in the [DL ICP4 folder](https://github.com/eldq5d/UMKC-490-Python/tree/master/DL%20ICP4/DeepLearning_Lesson4_SourceCode).

We start with the usual importing of libraries and also add a function that will keep track of the length of time it takes for the optimization to occur:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%207.57.57%20PM.png?raw=true)

Next, we import the training file and start building the database:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%208.00.51%20PM.png?raw=true)

Then we define our parameters, including learning rate, tf graph inputs, and our weights and biases:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%208.01.09%20PM.png?raw=true)

We then begin defining our RNN model function. In these lines of code you can see that I left in the code to do a single-layer LSTM model:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%208.01.26%20PM.png?raw=true)

Defining our loss and optimizer, we use the AdamOptimizer here, as well as defining how we want to evaluate our model and initializing all global variables:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%208.01.45%20PM.png?raw=true)

Then, because we do want to visualize our model in our TensorBoard, we launch the graph session:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%208.01.58%20PM.png?raw=true)

And finally run the model with our dictionary and print the outputs:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-11%20at%208.02.27%20PM.png?raw=true)

Our graphs comparing the RNN and LSTM models can be found below, where orange is the RNN and the darker red is the LSTM:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-10%20at%208.23.53%20PM.png?raw=true)
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-10%20at%208.26.08%20PM.png?raw=true)

To compare these results with the results we get from the CNN model, I will attach the results from the CNN model here:
---------------------------
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP5/Wiki%20Images/Screen%20Shot%202017-12-10%20at%208.34.12%20PM.png?raw=true)

These results clearly show that the CNN model is the most effective model to use for text classification.