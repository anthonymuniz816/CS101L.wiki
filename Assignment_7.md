In this lab we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then yourprogram will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.  There are many ways to split this string data.

Answer:
![](https://github.com/anthonymuniz816/CS101L/blob/main/Assignment_7/Screenshots/Screen%20Shot%202021-10-24%20at%205.44.20%20PM.png?raw=true)

To solve this problem, I first created a function that would ask the user for the minimum mpg they were looking for. This function didn't continue until the user input a number between the correct parameters of 1-100. The next function I created asked the user for the name of. the file they wanted to access the information from. This function keeps asking until the user input the correct file name. The next function asked the user for the name of the file they want the information to output to. The last function I created I named the "main()", it simply combined all of the functions in a way that would make they work coarsely with one another. Lastly, to make the whole program work, I called the main function. 

Input/Output Example:
![](https://github.com/anthonymuniz816/CS101L/blob/main/Assignment_7/Screenshots/Screen%20Shot%202021-10-24%20at%205.45.28%20PM.png?raw=true)