### Makefile template

You are not required to submit a makefile in your assignments. 
In each assignment description, we will provide you with the exact commands we will use 
to compile and to run your code. 
It is your responsibility to ensure these commands would work as required when run inside your assignment directory 
(that is, inside the directory we get when extracting your submitted .zip file.). 

For your convenience, you can use a makefile in order to pack together commands you’ll use frequently 
throughout your development process.  We provide you here with a 

```
compile: bin
	javac -cp src -d bin src/*.java

run1:
	java -cp bin Task1MainClass

run2:
	java -cp bin Task2MainClass

bin:
	mkdir bin
```
