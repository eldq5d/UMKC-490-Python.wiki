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

## Task 3 #
Task: Implement SVM classification
1. Choose one of the dataset using the datasets features in the scikit-learn(you should not select the same dataset in the class
2. Load the dataset
3. According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)
4. Fit the model on the training data
5. First apply linear kernel
6. Apply the accuracy
7. Then apply RBF kernel instead of linear
8. Report your view if changing the kernel affect the accuracy of your model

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