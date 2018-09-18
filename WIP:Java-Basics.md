# Java Basics
This page is intended to give an overview of the basics of controlling instruments. This includes:
* Varaibles
* Methods
* Classes and objects
* Layout of a Java program

## Varaibles, objects and classes
In Java, variables are "strongly typed", meaning whenever you declare a variable you must also declare what type of variable it is. Java has 8 different types you can use in total, listed below:
```Java
int     integer              = 304;              // "Whole number"
short   shortInteger         = 3;                // A short "whole number"
long    longInteger          = 3000000000000000; // A long "whole number"
float   decimalNumber        = 3.45;             // A floating-point number (ie not an integer)
double  preciseDecimalNumber = 3.45867474637395; // A floating-point number with double the places
char    singleCharacter      = 'A';              // A single text character
boolean trueOrFalse          = true;             // Boolean, can be true or false
byte    oneByteOfData        = 100;              // A single byte (8 binary digits)
```
However, you are very unlikely to use anything outwise of `int`, `double` and `boolean` in the context of JISA.

## Methods
As well as defining what type a variable is, when defining a function/method you will also need to specify what type of variable it will return. For example, below is a method that takes two ``double`` arguments and returns their sum:
```Java
double addNumbers(double number1, double number2) {
    
    double number3 = number1 + number2;
    return number3

}
```
If your method is not to return any value then you should specify its return type as ``void``:
```Java
void outputNumber(double number1) {

    // Prints the number to the terminal
    System.out.println(number1);

}
```

## Classes and objects
Anything that has more complexity than one of the basic data types defined previously is represented as an "Object". These look just like variables in-code but can contain other variables/objects and method "inside" them, accessed by use of a dot: ``.``.

For example, let's suppose that ``myObject`` is an object and has two variables named ``var1`` and ``var2`` and a method called ``doTheThing()``, we would access them like so
```Java
myObject.doTheThing();
myObject.var1;
myObject.var2;
```
The structure of an object is defined by its "class". 