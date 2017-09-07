## Task 1 #
Read a file which includes at least two paragraphs. Calculate the word frequency for each word in the file. the steps to do so:
1. Split the words in the file
1. Use a loop to iterate over the words.
1. Add the first word to the file, put the value 1
1. Add the second word to the file, put the value 1.
1. If you're faced with a word that you have already added to the file, just update the value
1. Finally, you will have a filewhich includes all the words with their counts, ex:{“Is”: 5, “politics”:3, “country”:1, ...}

The following are screenshots of the program.

Here is the code for the program:

![Task-1-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab1%20Task%201%20code.png?raw=true)

The first few lines of the code receive the input file from the user, open the document with read access and assign it to the variable infile, assign each line of the file to the variable line, and then declare two lists. 

A while loop is then initiated in which each line is read, splitting each word into strings by spaces, and adding those words to the list listOfWords.

The for loop is used to count each word and appends that number to a separate list, freqOfWords.
The last step combines the two lists into a single list via the zip function and then utilizes the set function so that the final list printed contains repeated words only once.

Here is the image of the program after being run:
![Task-1-run](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%201%20run.png?raw=true)