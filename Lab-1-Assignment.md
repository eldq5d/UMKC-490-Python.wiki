## Task 1 #
Task: Read a file which includes at least two paragraphs. Calculate the word frequency for each word in the file. the steps to do so:
1. Split the words in the file.
1. Use a loop to iterate over the words.
1. Add the first word to the file, put the value 1.
1. Add the second word to the file, put the value 1.
1. If you're faced with a word that you have already added to the file, just update the value.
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

## Task 2 #
Task: Write a Python program to check if a string contains all letters of the alphabet.

The following are screenshots of the program.

Here is the code for the program:
![Task-2-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%202%20code.png?raw=true)

The first couple lines receive an input string from the user and establish alphabet as a list containing each letter of the alphabet. The third line turns all letters in the input string into characters and stores them in the list charList.

The for then evaluates if all characters i in charList also appear in alphabet list, and if yes prints the line stating as much. If not, it notifies the user that all letters of the alphabet are not present in the input string.

Here is a screen shot of the program run without all characters of the alphabet:
![Task-2-runFalse](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%202%20run%20T.png?raw=true)

And a shot of the program run when all letters ARE present:
![Task-2-runTrue](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%202%20run%20F.png?raw=true)

## Task 3 #
Task: Write a Python program to find those numbers which are divisible by 5 and multiple of 2, between 700 and 1700.

The following are screenshots of the program.

Here is the code for the program:
![Task-3-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%203%20code.png?raw=true)

The first line introduces the for statement that establishes the range for the program, 700 - 1700.
The second line looks to see if the number is divisible by 5 (if yes, the modulus will result in 0 and proceed to the next step). The next step checks to see if the number is also divisible by 2 and if that is also true, the number prints. If not, the counter increases and runs the loop again. Etc. etc. until the range is exhausted.

Here are two screen shots of the first and last parts of the program run:
![Task-3-run-top](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%203%20run%20Top.png?raw=true)
* 
* 
* 
![Task-3-run-bottom](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/Lab%201%20Task%203%20run%20Bottom.png?raw=true)

## ICE 5 from 9/1 : Draw a Game Board#
Task: Ask the user what size game board they want to draw, and draw it for them to the screen using Python’s print statement.

The following are screenshots of the program.

Here is the code for the program:
![ICE-5-code](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/ICE%205%20code.png?raw=true)

The first few lines receive inputs from the user for the game board width and height.
The first if statement checks for height inputs larger than 6 because at that point the program needs to print the outputs slightly differently for the sections to all come out looking right.
The second if statement is included so that the final line is printed.

Here are screen shots of a few different types of user inputs:
![ICE-run-3](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/ICE%205%20run.3.png?raw=true)

![ICE-run-8](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/ICE%205%20run.8.png?raw=true)

![ICE-run-3-8](https://github.com/eldq5d/UMKC-490-Python/blob/master/Lab1/Images/ICE%205%20run.3.8.png?raw=true)