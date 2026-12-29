![LOGO](https://github.com/HamishHamiltonSmith/Huffle/blob/main/assets/banner.png)

# Overview

Huffle is a simple, imperative programming language built with C++. It was designed to seamlessly bind graphics programming with imperative logic. I created it as an attempt to combining the utilities of JavaScript with markups like HTML (a bit like modern JSX does). It features:
- Simple GUI controls (through SFML 2.0)
- Syntax/Cast/Parse/Runtime error reporting with line flagging
- Variables, Type conversions, I/O
- Iteration & conditional evaluation
- Simple user-defined functions
- Naitive functions for mathematics, control flow and more (mostly C++ Bindings)
  
The interpreter architecture of Huffle is based off a Java language called Lox. [Check it out here!](https://www.craftinginterpreters.com/the-lox-language.html)

# Example Program
### main.huff
```
// Move a red square around by typing distances
udv window = page();
udv x = 450;
udv y = 200;

while (true) {
    // Paint over the window, then draw the square in its new position
    RECT(window, 255, 255, 255, 1000, 500, 0, 0);
    RECT(window, 220, 50, 50, 100, 100, x, y);
    TEXT(window, "Square is at x = " + toStr(x) + ", y = " + toStr(y), 20, 20, 20);
    updatePage(window);

    udv dx = in("Move right by (q to quit): ");
    if (dx == "q") {
        leave();
    }
    x = x + toNum(dx);
}
```
### Output after entering 20
![Output](https://github.com/HamishHamiltonSmith/Huffle/blob/main/assets/example_output.png)


# Installation
## Linux
Huffle requires SFML 2.0 as a dependency to handle graphics programming. [See the SFML installation guide](https://www.sfml-dev.org/download/sfml/2.0/#linux). Using apt, run:

```sudo apt-get install libsfml-dev```

Then compile the interpreter found under `src/`:

```g++ interpreter.cpp -std=c++20 -lsfml-graphics -lsfml-window -lsfml-system -o huffle```

To run huffle code, execute the interpreter with a file parameter, eg:

```./huffle filename.huff```

# Basic Documentation

## Graphics

### Creating a page
To define a page, use the `page` function and assign an access variable. I.e:

```
udv window = page();
```

Every time you add something to a page, call `updatePage(window)` to see your changes. To keep a page open, use a `while` loop. I.e:

```
udv window = page();
while (true) {
  updatePage(window);
}
```

### Drawing Rectangles
Use `RECT(window, r, g, b, width, height, posX, posY)` to draw a rectangle on `window`.

```
// Clear the window and draw a red rectangle at position x, y
udv window = page();
udv x = 200;
udv y = 100;
RECT(window, 255, 255, 255, 1000, 500, 0, 0);
RECT(window, 220, 50, 50, 100, 100, x, y);
updatePage(window);
```

### Writing Text
Use `TEXT(window, text, posX, posY, fontSize)` to draw text to `window`.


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
 
Functions support return values and can take parameters. Here is a basic example:
 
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
sqrt( n1, n2 ) - take the n2th root of n1 (both doubles)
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
len( str ) - get length of string as double
```

### Execution

```
leave() - exit the program
```

## Comments

To begin a comment, use a `//` token. Each comment can only span a single line.

## Error Reporting 
Huffle classifies errors into three categories:
* Unexpected sequence (syntax) errors
* Parse errors
* Cast errors
* Runtime errors
In most cases, the Huffle interpreter can specify the line number of your program error.

# Roadmap

I have currently put Huffle's development on hold, but future expansions could include:

- Arrays + potentially other collection types
- Improved error reporting :heavy_exclamation_mark:
- More GUI controls :computer:
- A package management system
- An expanded standard library with more naitive functions
- An improved type system
- Advacned scoping and cleanup system
- A build system
