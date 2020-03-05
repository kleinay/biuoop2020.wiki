## Setup Assignment

The goal of this assignment is to get you through the technical requirements of the assignments of this course.
You will not be graded for this assignment. However, we strongly suggest you submit it, to verify that 
you have all prerequisite ready and you understand all submission instructions before you get into "real" assignments.  

## Personal Info Form

For the sake of fluent grading of your assignment, we require every student in the course to fill 
in a short [personal info form](https://forms.gle/VppN9xXf1LGq7oNy9). 
This will help us match your submitted assignments with your name and ID, 
track participants from an email threads, etc. 

**Please Fill the form now before proceeding.**      

## Working Environment Guide

We have prepared a detailed [technical guide](https://docs.google.com/document/d/1L5ryhn8VO73n19YRb6iNMXXYl0vDo0m84YIN3_Rd3Ao/edit?usp=sharing) 
with general things you should probably know, especially when working from Windows. Have a look.

## Install Java

Install the Java Development Kit (JDK). 
This year, we will use the most recent Java version, which is Java 13.
Download the installation file from [here](https://www.oracle.com/java/technologies/javase-jdk13-downloads.html) and run it.

## Make sure that your installation is working

Open up a terminal window, and issue the following commands:

```
java -version

javac -version
```

You should see output similar to:
```
java version "13.0.2" 2020-01-14
Java(TM) SE Runtime Environment (build 13.0.2+8)
Java HotSpot(TM) 64-Bit Server VM (build 13.0.2+8, mixed mode, sharing)
```

and
```
javac 13.0.2
```

## Write, Compile and Run a simple program

1. Create a file named `HelloWorld.java`
2. Enter the following content:
```java
/**
 * @author Someone
 */
public class HelloWorld {
   /**
    * This is a traditional demo class to demonstrate how to
    *  write, build and run a Java program.
    *
    * @param args command line arguments.
    */
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println("Hi");
        }
    }
}
```
3. Compile the program using: `javac HelloWorld.java`
4. Verify that a corresponding `HelloWorld.class` file is created.
5. Run the compiled program: `java HelloWorld`

You should see the output
```
Hi
Hi
Hi
Hi
Hi
```

## Make sure you understand the Submission Instructions

You will submit your assignments through the [Submission System](http://submit.cs.biu.ac.il)

Please read the general [[Submission Instructions]] for the course. 
You must fully understand and follow these instructions for every assignment in this course.
Now is a good time to carefully read it and to follow the instructions provided there. 

Read and follow the instructions in the [[CodingStyle]] page. 

You may ask questions on [piazza](https://piazza.com/class/k71zixwdb8t11c).