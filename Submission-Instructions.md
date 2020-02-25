**These instructions are required for ALL the code you submit**

Please follow them completely, or we will not be able to grade you code, and you will receive a 0 grade for the assignment.

* Use the [submit](http://submit.cs.biu.ac.il/) system.
* All your code should reside in a single `.zip` file named `assN.zip` where `N` is the assignment number.
* When the zip file is extracted, it should create a sub-directory called `src`. 
All your other code should reside under the `src` directory. 
You can create other directories if you want.
* When compiling your code, we will export the compiled `.class` files into a sub-directory named `bin`. 
This is a common project structure.  
* We may ask you to call certain classes in certain names. Please do so.


We should be able to run the following commands (on unix) to run your code:
```bash
unzip ass1.zip
[compilation command]
[execution command]
```

where `[compilation command]` and `[execution command]` will be defined for you in each assignment description.

**TIP** you may want to also run the [checkstyle](CodingStyle) on all your code when testing your code, 
and verify that it runs smoothly before you submit.

**TIP2** You may want to pack together commands you’ll use frequently throughout your development process,
that is - compilation, execution, and checkstyle. 
You are encouraged, but not obligated, to use a [makefile](makefile-template.md)
for this purpose. 

**User IDs**

* On the main class `.java` file (or any file with a `main` function), 
add your ID in a comment on the head of the file. 



### An example

Assuming we had assignment number 99, with two task: in task 1 your program was requested to print "Hello Task1", 
and in task 2 your program was requested to print "Hello Task2". 
Then the following file is a valid submission: [ass99.zip](data/ass99.zip)


