## Task 1 #
Task: Write a program that accepts a sentence as input and removes duplicate words. Sort them alphanumerically and print.

Here is the code for the program:
![lab2.1-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab2.1.png?raw=true)

The first line requests a sentence from the user and assigns the input to the variable 'user'. The next few lines are set up to remove any punctuation that may be part of the sentence input by the user and replaces these characters with a blank space. Then we split the input sentence stored in 'user' by looking for blank spaces and save the outcome as a new variable, 'secondSet', which should now have our input sentence separated into words. In order to remove repeated words, we use set - this is also useful because we can easily sort a set which will put our words into alphanumerical order.

Finally, we print and have our beautifully sorted set of words:
![lab2.1-run](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab%202.1%20-%20run.png?raw=true)

## Task 2 #
Task: With any given number n, write a program to generate a dictionary that contains (k, k*k). Print the dictionary generated; the series should include both 1 and k.

Here is the code for the program:
![lab2.2-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab2.2.png?raw=true)

We start by requesting an integer input from the user to create a dictionary. We then create the dictionary behind the scenes and start with it empty. The logic here is pretty simple: we set a range to include the user's input integer, and then iterate over the for loop, adding i and i*i to the dictionary each time.

Finally, we print:
![lab2.2-run](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab2.2%20-%20run.png?raw=true)

## Task 3 #
Task: Write a python program to create a management system.
Your code should have:
1. At least five classes
1. _init_ constructor in all the classes
1. Inheritance at least once
1. One super call
1. Use of self
1. At least one private data member
1. Multiple Inheritance at least once
1. Instances of all classes showing the relationship between them

Here is the code for the program:
![lab2.3](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab%202.3.png?raw=true)
![lab2.3(1)](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab%202.3(1).png?raw=true)

You can see in the code that there are 5 distinct classes - Person, Passenger, Employee, Flight, and Baggage. Passenger and Employee are both subclasses of Person, and Baggage is a subclass of both Person and Flight.

At the end of the code, we create instances for each class showing how they're all related and then print a couple for demonstration:
![lab2.3-run](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab%202.3%20-%20run.png?raw=true)

## Task 4 #
Task: Using Numpy, create random vector of size 15 and replace the maximum value by 100.

Here is the code for the program:
![lab2.4-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab2.4.png?raw=true)

We start by declaring a 1X15 Numpy matrix filled with random numbers and assigning it to variable 'a'. I chose to use integers from 0-200 because it looks much nicer with integers and it can be easily seen when the largest number is replaced by 100. For reference, we print this first matrix. Then, we find the maximum value in 'a' and use Numpy's .place to replace it with 100. 

Finally, we print:
![lab2.4-run](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab2/WikiImages/Lab2.4%20-%20run.png?raw=true)