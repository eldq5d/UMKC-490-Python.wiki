## Task 1 #
Task: Pick a dataset and make one prediction model using Linear regression.

For this task, I chose to work with the diabetes database. See code below:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.1%20-%20code.png?raw=true)

When the program runs, you get a nice pretty graph demonstrating the linear regression model:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab3.1%20-%20run.png?raw=true)

## Task 2 #
Task: Implement K-means clustering on provided customers.csv file into five clusters.

For this task we were given a file in class which had a lot of extraneous information. Before uploading it, I stripped out a lot of the information to make it easier for handling with the K-means clustering. Here is the code:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.2%20-%20code.png?raw=true)

When the code is run, you get a nice graph where the 5 clusters are easily distinguishable:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.2%20-%20run.png?raw=true)

## Task 3 #
Task: Implement SVM classification
1. Choose a dataset using the datasets features in the scikit-learn
2. Load the dataset
3. According to your dataset, split the data to 20% testing data, 80% training data
4. Fit the model on the training data
5. First apply linear kernel
6. Apply the accuracy
7. Then apply RBF kernel instead of linear
8. Report your view if changing the kernel affect the accuracy of your model

For this task, I chose to work with the digital dataset from the scikit-learn. See image of code below:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.3%20-%20code.png?raw=true)

Implementing the SVC with the kernel set to linear and with the kernel set to RBF was easy to do as it was as simple as switching out the model used for each case. In the code below you can see I commented out one or the other when running each.
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.3%20-%20code.png?raw=true)

For the first test, I ran the model with a linear kernel. Below is the accuracy of outcome:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.3%20-%20run%20linear.png?raw=true)

Secondly, I ran the code using the model with the kernel set to RBF. Below is this outcome's accuracy:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.3%20-%20run%20rbf.png?raw=true)

From these results, you can see that while the accuracy does change some between the two models, the difference is not incredibly large.

## Task 4 #
Task: Write a program that does the following that uses the simple approach below to summarize a text file:
1. Read the file
1. Using Lemmatization, apply lemmatization on the remaining words
1. Using POS, remove all the verbs
1. Calculate the word frequency of the remaining words
1. Choose top five words that has been repeated most
1. Go through the original text that you had in the file
1. Find all the sentences with those most repeated words
1. Extract those sentences and concatenate
1. Enjoy the summarization!

This task was actually kind of fun - moving through the steps one by one and seeing the outcomes was really cool. Here is the code for this program:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.4%20-%20code.png?raw=true)

We did have to set our environment in our IDE to use Python 2.7 as the libraries we called from are not included in Python 3, so that was a bit tricky in the beginning, but we quickly found that making the switch between the two is actually really easy to do in PyCharm.

Here is an image of the sample beginning text:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.4%20txt%20file.png?raw=true)

And once summarized, we get this result:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab%203/Wiki%20Images/Lab%203.4%20-%20run.png?raw=true)

Fun exercise!