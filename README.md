![LOGO](https://github.com/HamishHamiltonSmith/Huffle/blob/main/assets/banner.png)


# Contents

- ***[About](#about)***
- ***[Roadmap](#roadmap)***
- ***[Usage](#usage)***
- ***[Documentation](#documentation)***

# About

Huffle is an imperative interpreted programming language built with C++, designed to seamlessly bind graphics with logic. I created it as a way of combining the utilities of JavaScript and markup like HTML (a bit like modern JSX). It features:
- Simple GUI Controls (through SFML)
- For & While loops
- Conditionals
- Functions (naitive and user defined)
- I/O
- Type conversions
- Arithmetic and logical evaluation
- Variables


# Roadmap

Huffle still has a long way to go before becoming a fully fledged and useful langauge. In the future I plan to use it as part of HALEX web infastructure - a sort of internet clone I am working on, but for now this repo has simply the core language features along with core graphics functionality. Future expansions could include:

- Add arrays + potentially other containers
- Improve error reporting :heavy_exclamation_mark:
- Add more GUI controls (via SFML) :computer:
- Add module system for file inclusion 
- Build up standard library with more naitive functions
- Improve type system
- Scoping 
- Add cmake build system

I will update this as the project progresses. 

# Installation

Huffle requires SFML as a dependancy to handle graphics programming. On linux, first compile the interpreter:

`g++ interpreter.cpp -std=c++20 [SFML flags]`

To run huffle code, execute the interpreter with a file parameter, eg:

`./a.out filename.huff`

# Documentation

I will release a proper docs page in the future, but for now here are the basics:
**Note semi-colons are required**


## Input/Output

Use the `out` keyword to ouput to standard output stream, ie:

```
out("hello world");
out(10+10);
```

You can also concatenate types, ie:

```
out("A cool number is " + toStr(23));
```


The `in` keyword takes a string by default (you can convert types with `toStr()` & `toNum()`), and outputs it before getting console input. This can then be stored or used:

```
udv name = in("Enter name: ");
out("Hello " + name);
```

## Variables & types
 
To define a varaible use the `udv` keyword. There are currently three built in types a variable like this can hold, thse are:
- Literals
- Doubles/Integers
- Booleans
 
```
//Comments can be used like this
 
udv food = in("What is your favourite food?");
out("I like " + toStr(food));
//Assignment
food = "pasta";
```
 
## Loops and conditionals
 
For loops work as standard - with a declaration, condition and increment, ie:
 
```
//For loop with scope
for (udv x=0; x<10; x=x+1) {
  out(x);
}
```
 
While loops are also familiar, with a simple condition:
 
```
while (true) {
  out("I love huffle");
}
```
 
 
As for conditionals, every conditional must start with an `if` statement, this can be extended with `else`, aswell as `elf` statements inbetween, like this:
 
```
udv pet = in("dogs or cats? ");
if (pet == "dogs") {
  out("Cool choice");
} elf (pet == "cats" or pet == "lions") {
  out("Very nice");
} else {
  out("??????");
}
```
 
## Functions
 
Functions now have return values, and can take parameters, including other functions! Here is a basic example:
 
```
func multiply(n1,n2) {
  return n1*n2;
}
 
out(multiply(10,5));
```

## Naitive functions

```
toStr( arg ) - attempts to convert type to string
toNum( arg ) - attempts to convert type to double
contains( str1, str2 ) - checks if a string contains another string
leave() - exits program
type( arg ) - gets type of argument (see c++ type codes)
length( str ) - gets length of string as double
```
 
 
There is a quick walkthough for getting started, soon there will be more detailed documentation!


