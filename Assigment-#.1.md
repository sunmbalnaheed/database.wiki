## Q#1: What is Class in java?

In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods).

## What is an object?

An object can be a variable, a data structure, or a function. In class-based object-oriented programming paradigm, "object" refers to a particular instance of a class where the object can be a combination of variables, functions, and data structures.

## Q#2: Difference between local and class variable?

****local:****  A local variable in Java is a variable that’s declared within the body of a method. Then you can use the variable only within that method. Other methods in the class aren’t even aware that the variable exists
****class var:****The class variables must have the keyword static as the modifier and are declared inside a class body but outside of any method bodies.
Only one copy of class variables are created from the point the class is loaded into the JVM until the the class is unloaded, regardless of the number of object instances that are created from that class.
If one object instance of that class changes the value of a class variable then all the other instances see the same changed value.