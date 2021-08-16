[Java 8 Lambda Basics 5 - Passing Behavior in OOP](https://www.youtube.com/watch?v=nL7H4F_ly_k&list=PLqq-6Pq4lTTa9YGfyhyW2CqdtW9RtY-I3&index=5)

Let's look at the problems we have with OOP and how functional programming tries to solve this problems.

## Code in OOP
* Everything is an object: You can't have a piece of code that can be in isolation, it always has to be part of a class.
* All code blocks are "associated" with classes and objects

When you design your software you tend to think of nouns or things rather than actions or verbs, it's always a thing.

Let's say you want to write a method that greets somebody and prints a message to the console. You can not put a function isolated on its own, you have to make it part of a class. You'll have to create a Greeter class that has the greeting method.

```java
package io.javabrains;

public class Greeter {

  public void greet() {
    System.out.println("Hello, World!");
  }

  public static void main(String[] args) {
    Greeter greeter = new Greeter();
		
    greeter.greet();
  }
}
```