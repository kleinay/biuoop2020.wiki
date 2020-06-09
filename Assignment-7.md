Due date: June 30, 2020. 23:59.

Responsible TA: Arie Cattan


## Update (9.6.2020)

Examples of block and level definitions can be found in [this folder](ass7/resources.zip). 

# Java I/O: Reading and Writing Files
## High-scores, level-specification files.

## Introduction

In this assignment we will continue working on the Arkanoid game.

We will extend the game to support an opening Menu-screen, which will allow us to start a new game, 
see the current high-score, or quit the game. 


We will be saving the high-score of the player across different games.  
This means that we will be using `Java I/O` to read and write files.  
Another change from the previous assignment is that in this assignment, 
the different levels will not be hard-coded in your code,
but instead will be read from level-description files.  
We will also be practicing the concept of `Factories` -- object that create other objects. 
We will also practice a bit of **java generics**.


## Part 1: Keeping Highest Score

We would like to keep the highest score of players across previous games. 
This score will be saved in a file, and will be updated at the end of each game if the current score
is higher than the highest score so far.

The highest-score file name should be `highscores` and should be located in the folder the game was run from. 
This file will include only one single line with the following content:
`The highest score so far is: XXX`.

If it is the first time we run the game, you need to create the file with the current score.
At the end of the next time we run the game, you need to compare the new score with the highest score stored
 in the file and update the file only if you reach a highest score.
 

## Part 2: Opening Menu

Currently, we need to wait until the game is over just to see the high-score.
What will we do if we just want to brag to our friends with our highest score achievement?
Should we play an entire game?

We will add an **opening menu** to our game.  When the game starts, the user will see a
screen stating the game name (Arkanoid), maybe some graphics, and a list of several options
of what to do next. Currently, the options will include:

* Press "s" to start a new game.
* Press "h" to see the highest score.
* Press "q" to quit.

However, we will be creating a general menu viewer, so we could easily extend it later
with more options, and maybe re-use it in other situations.

This is how the Menu will be used:

```java
Menu<String> menu = new MenuAnimation<String>("Menu Title", ...);
// the parameters to addSelection are:
// key to wait for, line to print, what to return
menu.addSelection("a", "First Choice", "option a");
menu.addSelection("b", "Second Choice", "option b");
menu.addSelection("c", "Third Choice", "option c");

AnimationRunner runner = ...;
runner.run(menu);  
// A menu with the selections is displayed.
// Runs until user presses "a", "b"  or "c"

String result = menu.getStatus();
// result will contain "option a", "option b" 
// or "option c"
System.out.println("You chose:" + result);
```

Notice the use of **generics** in the menu definition:
```java
Menu<String> menu = new MenuAnimation<String>("Menu Title", ...);
```
This is used to specify the return type expected from the menu.
By using generics, we allow the menu to be used with different
return types.  For example, if we want the selection to result in a `java.awt.Color`
object instead of a String, we could do:

```java
Menu<java.awt.Color> menu = new MenuAnimation<java.awt.Color>("Menu Title", ...);
// the parameters to addSelection are:
// key to wait for, line to print, what to return
menu.addSelection("a", "First Choice", java.awt.Color.RED);
menu.addSelection("b", "Second Choice", java.awt.Color.BLUE);
menu.addSelection("c", "Third Choice", java.awt.Color.GREEN);

AnimationRunner runner = ...;
runner.run(menu);  

java.awt.Color selectedColor = menu.getStatus();
```

Our Menu will need to be displayed on screen, so it will be an `Animation`. Unlike the other animation loops we had, this one will need to return a value when it is done. 
We may want to add a nice background to our menu. For this, we will provide it with a method that will accept a background sprite and display it.

Below is the `Menu` interface. Implement a `MenuAnimation` class implementing this interface.

```java
public interface Menu<T> extends Animation {
   void addSelection(String key, String message, T returnVal);
   T getStatus();
}
```

### Menu Actions

Our menu will be run in a loop like the following:

```java
while (true) {
   animationRunner.run(menu);
   status = menu.getStatus();
   // do something according to status:
   // play a game, show high score, or quit
}
```

What will the type of status be, and how will we use it?
One option would be to make the returned status a String:

```java
// BAD SOLUTION
menu.addSelection("s", "Play", "game");
menu.addSelection("h", "High Score", "score");
// ...
while (true) {
   animationRunner.run(menu);
   String status = menu.getStatus();
   if (status.equals("game")) {
      // play game
   } else if (status.equals("scores")) {
      // show scores
   } 
   // ...
}
```

This will work, but it is a bad design, for two reasons:

1. We are using strings to communicate between objects, so
   there are no compile time checks for correctness.  If we wrote
   "score" in one place and "scores" in another, this will result
   in an annoying hard-to-catch bug.

2. We have an "if-else" condition on the return type -- if we want to
   add or change a menu item, we now need to change two different places:
   where the item is added to the menu, and when the item is used after getStatus().

Instead, we prefer to tell the menu in advances what we would like to happen when the selection is made, and then, when a user makes a selection, the menu will return to us the action we wanted to happen. To do this, we will define a `Task` interface. A task is something that needs to happen, or something that we can `run()` and return a value.

```java
public interface Task<T> {
   T run();
}
```

For example, we can have a `ShowHiScoresTask`:
```java
public class ShowHiScoresTask implements Task<Void> {
   public ShowHiScoresTask(AnimationRunner runner, Animation highScoresAnimation) {
      this.runner = runner;
      this.highScoresAnimation = highScoresAnimation;
   }
   public Void run() {
      this.runner.run(this.highScoresAnimation);
      return null;
   }
}
```

Here, we do not need to return anything from the `run()` method, so we pass `Void` as the return type, and return null from the method.   In other situations, we may want to return something from the task, in which case we will specify the appropriate return type.

```
A note about the Void type:
===========================
Java uses the `void` primitive in order to signify "nothing", or "no return type". 
However, "void" cannot be used in a generics definition, and for this reason we 
have the "Void" type (upper case) which is a class, and thus can be used with generics.
The `Void` class is a class from which no objects can be created (it has a private
constructor), so methods that return Void are forced to return null, which is a way
to ensure they don't have any "real" return value.
```

We can then have a menu holding tasks, and after a selection is made, we just run the selected task:

```java
Menu<Task<Void>> menu = new MenuAnimation<Task<Void>>();
menu.addSelection("h", "Hi score", new ShowHiScoresTask(runner, score));
// ...
while (true) {
   runner.run(menu);
   // wait for user selection
   Task<Void> task = menu.getStatus();
   task.run();

   ...
}
```

You need to implement your menu selection using the `Task` interface.

**Anonymous Classes** it may seem cumbersome to create a class and give it a name just to define a task we will run later. We are only going to have one object of this class, and we are going to use it only in one place...  While it is perfectly OK to create such a class and give it a name, java (and other languages) provides us with a shortcut called Anonymous Classes.  Anonymous classes are classes without a name. This is how it works:

```java
public class Example {

   public void foo() {

      final String a = "this";

      Task<Integer> t = new Task<Integer>() {
        
         String b = "that";
         Integer number = 20;

         public Integer run() {
            System.out.println("The message is:" + a + " " + this.b);
            this.number++;
            return this.number;
         }
      };

      int result = 0;
      for (int i = 0; i < 5; i++) {
         result += t.run();
      }
      System.out.println("result:" + result);
   }

   public static void main(String[] args) {
      Example example = new Exapmle();
      example.foo();
   }
}

```

Here, we define a variable called `t` of type `Task<Integer>`, create an anonymous class that implements the `Task<Integer>` interface, that has two members, `b` and `number`. It also accesses the variable 'a' from the containing method. We then call the `run` method using `t.run()`.

Anonymous classes have the benefit of being able to access members of the class they are defined in (without the `this` prefix as it will points to members inside the anonymous class), or final variables in the method they are defined in (such as `a` in our example).

Notice that this is the only way we can instantiate an Interface directly: by providing an inline implementation of the methods it requires. 

For more information on anonymous classes, see [here](http://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html)

You may want to use anonymous classes for the tasks in your menu.

### Outcome of this part

Change your code so that when the program is run, it behaves according to the following diagram:

![State Diagram](ass7/gameflow.jpeg)

The player is presented with an opening menu, 
from which he can choose to play a game or view the high score. 
When he is done playing or viewing score, he sees the opening screen again and so on, 
until he decides to quit the game by pressing `q`.  Your menu needs to hold `Task` objects, as described above.

To easily quit the game, you will want to read about: [System.exit()](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#exit(int).

## Part 3: Levels IO

In the previous assignment, we introduced the `LevelInformation` interface for defining the
layout and behavior of each level, and the given levels were implemented in code: adding a new level to the game meant writing the code for the new level and re-compiling the game.

An alternative approach, which we will use in this assignment, is to extract the level specification out from the code and into a configuration file.  The program will read the levels information from the file, and produce matching LevelInformation objects.  For this to work, we need, of course, to define a **file format**: a specification detailing the structure of the configuration file, the meaning of each element in the file, and a mapping between the information in the file to the level information.

Our file format is detailed below. You will need to write code that can read level specification files and produce `LevelInformation` objects.

### Why separate the level definitions from the code?

An important benefit of separating the level definitions from the game code and placing them in human-readable files with a known format, is that now we can design new levels without
doing any programming.  We could delegate the job of level design to "Level Designers", who are people that have a different set of skills than that of programmers (for example they know about graphic design and the psychology of what makes games fun to play), and will do a better job at designing levels than a programmer.  When the level definitions is in external file, the level designers can do their work and design levels without ever interacting with a programmer.  

(In our project, the file format is human readable, and you are expected to edit it using a text-editor.  In a larger project, with a more complex file format and level structure, it may make sense to create a specialized program that the game designers will use to design levels. This program will then produce the level-specifications files as its output. These files can then be read by the game program.  The key point is, again, to separate the design process from the actual code, and put the level definitions and graphics in a place which is external to the code.)

### Format Overview
The level specification file format will be based on human-readable text files. This means the information is written to the file in textual form (as opposed to binary form), and the files are editable in a text editor such as `notepad++` or `eclipse`.

The level specification format consists of two different file types `levels definitions` and `block definitions`.

* The `block definitions` format specifies a list of block types (each block has properties such as width, hit-points, appearance, and so on) and associates each type with a name. 

* The `levels definitions` format specifies a list of levels.  Each level contains information such as paddle size, level name, and blocks layout. The specification of the block layout refers to the block types defined in a `block definitions` file.

For the complete specification read: [[Levels Specification Files Format]]

You can also look at the [[Level Specification examples]].

### Reading the files:

You need to write code that will read the levels specification and produce LevelInformation objects.  This section provides some hints about how to do this.

**General**  
Use the Java I/O classes that you saw in the practical sessions to read the files line by line. Use methods of the String objects to interpret each line you read, and produce an appropriate output.

You probably want to have at least one class dedicated to reading each file format.

**Note about Block Definitions File**  

Notice that some blocks are drawn using an external image file. You will need to update the implementation of class `Block` to support this new feature. 

**Level Specification**

The job is simple, you will need to implement an object with a method that will get a file name and returns a list of `LevelInformation` objects:
```java
public class LevelSpecificationReader {

   public List<LevelInformation> fromReader(java.io.Reader reader) {
      // ...
   }
}
```

In order to do that, you will probably need some helper objects and methods.
Try thinking of the different parts of the problem that need to be solved:

* Splitting the file into levels, reading a single level specification block from file (from `START_LEVEL` to `END_LEVEL`). This task will get a `java.io.Reader` and return a list of strings.

* Understanding the content of the level specification of a single level: this will go over the strings, split and parse them, and map them to java objects, resulting in a `LevelInformation` object.

* Perhaps the most challenging part is creating the `List<Block>` list of blocks based on the information in the block-definitions file and the `BLOCK` part of the level specification (between `START_BLOCKS` and `END_BLOCKS`. The next section outlines the basis of this part.

* For parsing individual lines into their components, you will need to use various methods of the java's [String classs](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html). You are of course allowed to use regex if you want.

**Block Definitions**

The block definition files define a mapping from symbols to spaces and blocks. These symbols are then used in the level specification files to define the blocks that need to be created.
You will thus need a mechanism (object) with a method that will get a symbol and create the desired block.  You will implement a `BlocksFromSymbolsFactory` class, with at least the following methods:

```java
public class BlocksFromSymbolsFactory {
   // returns true if 's' is a valid space symbol.
   public boolean isSpaceSymbol(String s) {...}
   // returns true if 's' is a valid block symbol.
   public boolean isBlockSymbol(String s) {...}

   // Return a block according to the definitions associated
   // with symbol s. The block will be located at position (xpos, ypos).
   public Block getBlock(String s, int xpos, int ypos) {...}

   // Returns the width in pixels associated with the given spacer-symbol.
   public int getSpaceWidth(String s){...}
}
```

You could then use this class to convert the information in the `BLOCKS` sections of the levels specification files to a list of blocks.

You will also need a `BlocksDefinitionReader` class, that will be in charge of reading a block-definitions file and returning a `BlocksFromSymbolsFactory` object.

```java
public class BlocksDefinitionReader {

   public static BlocksFromSymbolsFactory fromReader(java.io.Reader reader) {
      // ...
   }
}
```

How will the `BlocksFromSymbolsFactory` be implemented? We suggest it will hold the following members:
```java
private Map<String, Integer> spacerWidths;
private Map<String, BlockCreator> blockCreators;
```

and have method implementations similar to the following:
```java
public int getSpaceWidth(String s) {
   return this.spacerWidths.get(s);
}

public Block getBlock(String s, int x, int y) {
   return this.blockCreators.get(s).create(x, y);
}
```

`BlockCreator` is an interface of a factory-object that is used for creating blocks:
```java
public interface BlockCreator {
   // Create a block at the specified location.
   Block create(int xpos, int ypos);
}
```

When reading the file, the code in `BlocksDefinitionReader` will create the appropriate `BlockCreator` implementations according to the definitions in the `bdef` lines, and populate the `BlocksFromSymbolsFactory` with the `BlockCreator`s and their associated symbols.

**Colors**

You may find a class such as the following useful:

```java
public class ColorsParser {
   // parse color definition and return the specified color.
   public java.awt.Color colorFromString(String s);
}
```

### Integrating the levels into the game

You should have a class named `Ass7Game`, containing a `main` method.
This program reads the levels information from a file whose name is specified as a command-line parameter 
(The file should also be relative to the `class-path` as described in the [[Levels Specification Files Format]] section).

When run without parameters, your program should read a default level file, and run the game accordingly. 
The location of the default level file should be hard-coded in your code, and be relative to the classpath_.


## What to submit

As always, we provide you with a [build.xml](code/ass7/build.xml) file.
You need to submit a file called `ass7.zip` containing all the classes and interfaces described above, as well as the 
resources (level specifications, block-definitions, images and so on) needed to run a complete game. 

We remind you that compiling your code should work using the command:

```bash
ant compile
```

and running it is with (should run also without args)

```bash
ant -Dargs="path_to_level_file" run
```

Like in the previous assignment, it is OK to have the `hashCode` checkstyle error.




## Clarifications and expected questions

* Yes, you can change signatures to add more arguments to methods and constructors.
* You are allowed to change the code from the snippets we provided here - 
they are meant to guide your work, not to restrain it. 
