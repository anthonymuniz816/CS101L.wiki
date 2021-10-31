We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a student’sgrade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.

Answer:

![](https://github.com/anthonymuniz816/CS101L/blob/main/Assignment_8/Screenshots/Screen%20Shot%202021-10-30%20at%2010.08.28%20PM.png?raw=true)

To solve this problem I started by creating two empty lists, one for test scores and one for assignment scores. Then I created a while loop, in the while loop I printed the Menu options and asked the user to input their choice. Depending on the choice that the user inputted, the program would do such thing. For example, if the user inputted 1, the program would ask the user to input a new test they wanted to be added. If the user inputted 2, the program would ask the user to input the test score they wanted to remove. If the user inputted 3, the program would clear all the test score. This is the same for inputs 4-6, just that for assignments score. If the user inputted D, it would display all of the information involving test scores and assignments. If the user inputted Q, the program would end. Lastly, if the user inputted something else that was not mentioned, the program would simply ask the user for their choice again. 

Input/Output Example:
![](https://github.com/anthonymuniz816/CS101L/blob/main/Assignment_8/Screenshots/Screen%20Shot%202021-10-30%20at%209.09.12%20PM.png?raw=true)