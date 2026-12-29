![LOGO](https://github.com/HamishHamiltonSmith/Huffle/blob/main/assets/banner.png)

# Overview

Huffle is a simple, imperative programming language built with C++. It was designed to seamlessly bind graphics programming with imperative logic. I created it as an attempt to combining the utilities of JavaScript with markups like HTML (a bit like modern JSX does). It features:
- Simple GUI Controls (through SFML)
- Comprehensive Syntax/Cast/Parse/Runtime error reporting with line flagging
- Iteration
- Conditional Evaluation
- Simple User-defined Functions (naitive and user defined)
- I/O
- Type conversions
- Arithmetic and logical evaluation
- Variables

# Example Program


# Installation
## Linux
Huffle requires SFML 2.0 as a dependency to handle graphics programming. [See the SFML installation guide](https://www.sfml-dev.org/download/sfml/2.0/#linux). Using apt, run:

```sudo apt-get install libsfml-dev```

Then compile the interpreter found under `src/`:

```g++ interpreter.cpp -std=c++20 -lsfml-graphics -lsfml-window -lsfml-system -o huffle```

To run huffle code, execute the interpreter with a file parameter, eg:

```./huffle filename.huff```

# Basic Documentation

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
 
## Used-defined Functions
 
Functions support return values and can take parameters, including other functions. Here is a basic example:
 
```
func multiply(n1,n2) {
  return n1*n2;
}
 
out(multiply(10,5));
```

## Mathematics
### Powers, Trigonometry & Logarithms

```
pow( n1, n2 ) - raise a double (n1) to the power of a double (n2)
sqrt( arg ) - take the square root of a double
sin( arg )  - sine of a double (radians)
cos( arg )  - cosine of a double (radians)
tan( arg )  - tangent of a double (radians)
asin( arg ) - arc sine of a double (radians)
acos( arg ) - arc cosine of a double (radians)
atan( arg ) - arc tangent of a double (radians)
```

### Decimal Manipulation

```
round( arg ) - round a double
floor( arg ) - floor a double
ceil( arg ) - ceil a double
```

## Other Naitive functions
### Type Operations

```
toStr( arg ) - convert type to string
toNum( arg ) - cconvert type to double
type( arg ) - fetch type of argument (based on C++ type codes)
```

### String utilities

```
contains( str1, str2 ) - check if str2 is a substring of str1
length( str ) - get length of string as double
```

### Execution

```
leave() - exit the program
sleep( n ) - pause execution for n milliseconds
```

## Comments

To begin a comment, use a `//` token. Each comment can only span a single line.

## Error Reporting 

# Roadmap

I have currently put Huffle's development on hold, but future expansions could include:

- Arrays + potentially other collection types
- Improved error reporting :heavy_exclamation_mark:
- More GUI controls:computer:
- A package management system
- An expanded standard library with more naitive functions
- An improved type system
- Advacned scoping and cleanup system
- A build system
