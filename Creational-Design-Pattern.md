### a) Factory Design Pattern

## When to use ?
Factory design pattern is used when we have a super class with multiple sub-classes and based on input, we need to return one of the sub-class.

The idea here is separation of concerns: If the code that uses the object also has enough information to instantiate it, you don't need a factory. However, if there is some logic or configuration involved that you don't want to have the API user to think about (or mess with), you can hide all that (and encapsulate it for reuse) in a factory.

## Points to note:
* Super class in factory design pattern can be an interface, abstract class or a normal java class.
* We can keep Factory class Singleton or we can keep the method that returns the subclass as static.
* Notice that based on the input parameter, different subclass is created and returned. getComputer is the factory method.

![Factory Design Pattern](http://cdn.journaldev.com/wp-content/uploads/2013/05/factory-pattern-java.png)

## Advantages:
1. Factory design pattern provides approach to code for interface rather than implementation.
1. Factory pattern removes the instantiation of actual implementation classes from client code. Factory pattern makes our code more robust, less coupled and easy to extend. For example, we can easily change PC class implementation because client program is unaware of this.
1. Factory pattern provides abstraction between implementation and client classes through inheritance.

## Factory Design Pattern Examples in JDK
1. java.util.Calendar, ResourceBundle and NumberFormat getInstance() methods uses Factory pattern.
1. valueOf() method in wrapper classes like Boolean, Integer etc.