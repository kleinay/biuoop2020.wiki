<h1>Assignment 1</h1>

- Please submit the following files:

    * AveragePrimes.java
    * TriangleCheck.java
    * CharCount.java

- Please submit the files no later then 25/03/2020 at 23:59.
- Algorithm efficiency will not be checked in this assignment.
- Reminder: Your code should follow the [[CodingStyle]],  Download the [Check Style](https://github.com/kleinay/biuoop2020/wiki/CodingStyle) files in order to make sure your [coding style](https://www.oracle.com/technetwork/java/codeconventions-150003.pdf) is correct.
<h2>Task 1</h2>
<p>Write the  class</p>

    public class AveragePrimes

Which receives an Integer n as an argument and prints out the average of all [prime numbers](https://en.wikipedia.org/wiki/Prime_number) between 2 and n. (including 2 and n)
<p>For example we can use n=5.
The prime numbers between 2 and 5 are: 2,3,5</p><p>
Their average is: (2+3+5)/3 = 3.33</p><p>
If the input argument is 1 or lower, the program should print “Invalid value”.</p><p>

Please notice:
* A prime number is a number which divides only by 1 and by itself.
* You can assume the inputs will be numbers.

Examples:
</p>

    >>java AveragePrimes 5
    3.3333333333333335

    >>java AveragePrimes 99
    42.4

<h2>Task 2</h2>
Write the class :

    public class TriangleCheck

which receives three decimal numbers as arguments: a,b,c

The program should check two things:

1. Can these three numbers represent the lengths of edges of a triangle.

2. Is one of the angels in this triangle 90 degrees.

If the input has less than 3 values or if one of the values is 0 or less, the program must print “Invalid input”.

If the edges could be a triangle it should print: “triangle!”

If they’re also a right angled triangle it should print “right angled!”.

If they’re not a triangle at all, it should print only “not triangle”.

You can assume the inputs will be numbers.

	Examples:

    >>java TriangleCheck 3 4 5
    triangle!
    right angled!

    >>java TriangleCheck 3 4 6
    triangle!

    >>java TriangleCheck 3 4 12
    not triangle

<h2>Task 3</h2>
Write the class

    public class CharCount

which receives a number of words (strings separated by a space) and one char as  the last arguments.

The program should print two groups of words: first the words in which the char appears , and then the rest of the words.

Each group of words should be printed in the order that they were recieved.

If the last input is not a char of if there are less then 2 inputs the program should print out: 'Invalid input'


Examples:

    >>java CharCount henry is thinking on muffins f
    muffins
    henry
    is
    thinking
    on

    >>java CharCount hello world big lovely day l
    hello
    world
    lovely
    big
    day


    >>java CharCount Hello world ds
    Invalid input


<h3>Helpful tips:</h3>
* Inside your `main` function, you receive the command line arguments as an array of Strings:
`public static void main(String[] args)` 
* If you have a string str and an array arr :
* Check string length - [str.length()](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/String.html#length())
* Check the array size - [arr.length](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/reflect/Array.html)
* Get a substring - [str.substring(int i, int j)](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/String.html#substring(int)) - from the i index (including) to the j index (not incuding) - example: "Hello World".substring(1,7) → “ello W”
* Get element from array by index - [arr.index](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/reflect/Array.html)
* Get char from string by index - [str.charAt(index)](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/lang/String.html#charAt(int))

<h3> build.xml file </h3>
Download our provided [build.xml](https://github.com/kleinay/biuoop2020/wiki/data/ass1/build.xml) 
and put it under the main directory of your assignment (in the same directory where you have a `src` subdirectory). 

<h4>Running Your Tasks</h4>
<p>In order to compile and run your project, 
open the command prompt, navigate to the assignment directory, 
and type the desired `ant` commands:

       >> ant compile
       >> ant -Dargs="henry is thinking on muffins f" run3 
The last command will run target `run3` (corresponding to "Task 3"), and pass in "henry is thinking on muffins f" as command line arguments.