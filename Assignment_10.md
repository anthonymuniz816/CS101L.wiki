In this Exam you will ask the user for a text file to read.  You’ll want to read all the words and output a count of the words that are used the most.  ( We’ll only be concerned with words that have a length greater than 3 )  

Answer:
![](https://github.com/anthonymuniz816/CS101L/blob/main/Assignment_10/Screenshots/Screen%20Shot%202021-11-08%20at%2010.14.21%20AM.png?raw=true)

To solve this problem I first started by creating one big while loop and a try and except statement. In the try statement, I first started by opening the file and making a variable that reads the file, I also made a couple of for loops that would change the words in the file in a way that I could easily retrieve the information I needed. I split the whole file and made it into one big list, I then iterated through it and changed any word that had any punctuation at the end, made every word into lower case, got rid of any word that was less than three characters long and then counted the number of times the remaining words were in that list. Once that was done I sorted the list from greatest to least and displayed the first 10 words as they were the 10 most used in the file.

Input/Output Example:
![](https://github.com/anthonymuniz816/CS101L/blob/main/Assignment_10/Screenshots/Screen%20Shot%202021-11-08%20at%2010.17.32%20AM.png?raw=true)