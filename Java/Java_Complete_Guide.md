# Java Complete Guide
## Core Concepts, OOP, Collections, Streams & Modern Java

---

## Table of Contents
1. [Java Fundamentals](#java-fundamentals)
2. [Object-Oriented Programming](#object-oriented-programming)
3. [Data Types & Variables](#data-types--variables)
4. [Control Flow](#control-flow)
5. [Methods & Constructors](#methods--constructors)
6. [Exception Handling](#exception-handling)
7. [Collections Framework](#collections-framework)
8. [Generics](#generics)
9. [Lambda Expressions & Functional Interfaces](#lambda-expressions--functional-interfaces)
10. [Streams API](#streams-api)
11. [Multithreading & Concurrency](#multithreading--concurrency)
12. [Memory Management & Garbage Collection](#memory-management--garbage-collection)
13. [Java 8+ Modern Features](#java-8-modern-features)
14. [Best Practices](#best-practices)

---

# Java Fundamentals

## What is Java?

Java is a high-level, class-based, object-oriented programming language designed to have as few implementation dependencies as possible. It follows the principle of **"Write Once, Run Anywhere" (WORA)**.

### Java Architecture

```
┌─────────────────────────────────────────────┐
│          JAVA ARCHITECTURE                  │
├─────────────────────────────────────────────┤
│                                             │
│  .java file (Source Code)                  │
│           ↓                                 │
│  javac (Java Compiler)                     │
│           ↓                                 │
│  .class file (Bytecode)                    │
│           ↓                                 │
│  ┌─────────────────────────────┐           │
│  │  Java Virtual Machine (JVM) │           │
│  ├─────────────────────────────┤           │
│  │  1. Class Loader            │           │
│  │  2. Bytecode Verifier       │           │
│  │  3. Interpreter/JIT         │           │
│  │  4. Garbage Collector       │           │
│  └─────────────────────────────┘           │
│           ↓                                 │
│  Native Machine Code                        │
│           ↓                                 │
│  Execution on OS (Windows/Mac/Linux)       │
└─────────────────────────────────────────────┘
```

### Key Features

| Feature | Description |
|---------|-------------|
| **Platform Independent** | Bytecode runs on any OS with JVM |
| **Object-Oriented** | Everything is an object (except primitives) |
| **Robust** | Strong memory management, exception handling |
| **Secure** | Bytecode verification, no explicit pointers |
| **Multithreaded** | Built-in support for concurrent execution |
| **Interpreted & Compiled** | Compiled to bytecode, interpreted by JVM |
| **Automatic Memory Management** | Garbage collection handles memory |

### JDK, JRE, JVM

```
┌─────────────────────────────────────┐
│  JDK (Java Development Kit)         │
│  ┌───────────────────────────────┐  │
│  │  JRE (Java Runtime Env)       │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │  JVM (Java Virtual      │  │  │
│  │  │  Machine)               │  │  │
│  │  │  - Interpreter          │  │  │
│  │  │  - JIT Compiler         │  │  │
│  │  │  - Garbage Collector    │  │  │
│  │  └─────────────────────────┘  │  │
│  │  + Java Libraries             │  │
│  │  + Configuration files        │  │
│  └───────────────────────────────┘  │
│  + Development Tools                │
│    (javac, javadoc, debugger)       │
└─────────────────────────────────────┘
```

---

# Object-Oriented Programming

## The Four Pillars of OOP

### 1. Encapsulation

**Definition:** Bundling data (fields) and methods that operate on that data within a single unit (class), and restricting direct access to some components.

```java
public class BankAccount {
    // Private fields - hidden from outside
    private String accountNumber;
    private double balance;
    
    // Constructor
    public BankAccount(String accountNumber, double initialBalance) {
        this.accountNumber = accountNumber;
        this.balance = initialBalance;
    }
    
    // Public getter - controlled read access
    public double getBalance() {
        return balance;
    }
    
    // Public method - controlled write access with validation
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
        } else {
            System.out.println("Invalid amount");
        }
    }
    
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawn: $" + amount);
        } else {
            System.out.println("Insufficient funds or invalid amount");
        }
    }
    
    // No direct setter for balance - only through deposit/withdraw
}

// Usage
BankAccount account = new BankAccount("ACC001", 1000.0);
account.deposit(500);     // ✅ Controlled access
account.withdraw(200);    // ✅ With validation
// account.balance = 5000;  ❌ Cannot access - private
```

**Benefits:**
- ✅ Data hiding and protection
- ✅ Validation and business logic enforcement
- ✅ Flexibility to change internal implementation
- ✅ Better maintainability

### 2. Inheritance

**Definition:** Mechanism where a new class (child/subclass) inherits properties and behaviors from an existing class (parent/superclass).

```java
// Parent class (Superclass)
public class Animal {
    protected String name;
    protected int age;
    
    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public void eat() {
        System.out.println(name + " is eating");
    }
    
    public void sleep() {
        System.out.println(name + " is sleeping");
    }
    
    public void makeSound() {
        System.out.println("Some generic animal sound");
    }
}

// Child class (Subclass)
public class Dog extends Animal {
    private String breed;
    
    public Dog(String name, int age, String breed) {
        super(name, age);  // Call parent constructor
        this.breed = breed;
    }
    
    // Override parent method
    @Override
    public void makeSound() {
        System.out.println(name + " says: Woof! Woof!");
    }
    
    // New method specific to Dog
    public void fetch() {
        System.out.println(name + " is fetching the ball");
    }
}

public class Cat extends Animal {
    private boolean isIndoor;
    
    public Cat(String name, int age, boolean isIndoor) {
        super(name, age);
        this.isIndoor = isIndoor;
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " says: Meow!");
    }
    
    public void scratch() {
        System.out.println(name + " is scratching");
    }
}

// Usage
Dog dog = new Dog("Buddy", 3, "Golden Retriever");
dog.eat();         // Inherited from Animal
dog.sleep();       // Inherited from Animal
dog.makeSound();   // Overridden in Dog
dog.fetch();       // Specific to Dog

Cat cat = new Cat("Whiskers", 2, true);
cat.makeSound();   // Overridden in Cat
cat.scratch();     // Specific to Cat
```

**Types of Inheritance in Java:**

```
┌────────────────────────────────────────┐
│  INHERITANCE TYPES                     │
├────────────────────────────────────────┤
│                                        │
│  1. Single Inheritance                 │
│     Animal → Dog                       │
│                                        │
│  2. Multilevel Inheritance             │
│     Animal → Dog → Puppy               │
│                                        │
│  3. Hierarchical Inheritance           │
│     Animal → Dog                       │
│           → Cat                        │
│           → Bird                       │
│                                        │
│  ❌ Multiple Inheritance (Not Allowed) │
│     Dog extends Animal, Pet  ← ERROR   │
│     (Use interfaces instead)           │
└────────────────────────────────────────┘
```

**Key Points:**
- Use `extends` keyword
- Java supports single inheritance only (one parent class)
- Use `super()` to call parent constructor
- Use `@Override` annotation for clarity
- `protected` members are accessible in subclasses

### 3. Polymorphism

**Definition:** Ability of an object to take many forms. Same interface, different implementations.

#### A) Compile-time Polymorphism (Method Overloading)

```java
public class Calculator {
    // Same method name, different parameters
    
    public int add(int a, int b) {
        return a + b;
    }
    
    public double add(double a, double b) {
        return a + b;
    }
    
    public int add(int a, int b, int c) {
        return a + b + c;
    }
    
    public String add(String a, String b) {
        return a + b;
    }
}

// Usage
Calculator calc = new Calculator();
System.out.println(calc.add(5, 3));           // 8 (int version)
System.out.println(calc.add(5.5, 3.2));       // 8.7 (double version)
System.out.println(calc.add(1, 2, 3));        // 6 (three params)
System.out.println(calc.add("Hello", "World"));// HelloWorld (String version)
```

**Method Overloading Rules:**
- Same method name
- Different parameter list (number, type, or order)
- Return type can be same or different
- Resolved at compile-time

#### B) Runtime Polymorphism (Method Overriding)

```java
public class Shape {
    public void draw() {
        System.out.println("Drawing a shape");
    }
    
    public double calculateArea() {
        return 0;
    }
}

public class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a circle");
    }
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

public class Rectangle extends Shape {
    private double width;
    private double height;
    
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a rectangle");
    }
    
    @Override
    public double calculateArea() {
        return width * height;
    }
}

// Polymorphism in action
public class Demo {
    public static void main(String[] args) {
        // Parent reference, child objects
        Shape shape1 = new Circle(5);
        Shape shape2 = new Rectangle(4, 6);
        Shape shape3 = new Shape();
        
        // Method called depends on actual object type (runtime)
        shape1.draw();              // "Drawing a circle"
        System.out.println(shape1.calculateArea());  // 78.53...
        
        shape2.draw();              // "Drawing a rectangle"
        System.out.println(shape2.calculateArea());  // 24.0
        
        shape3.draw();              // "Drawing a shape"
        
        // Array of shapes - polymorphism
        Shape[] shapes = {
            new Circle(3),
            new Rectangle(5, 4),
            new Circle(7)
        };
        
        for (Shape shape : shapes) {
            shape.draw();
            System.out.println("Area: " + shape.calculateArea());
        }
    }
}
```

**Method Overriding Rules:**
- Same method signature (name + parameters)
- Must have IS-A relationship (inheritance)
- Cannot reduce visibility (can increase)
- Cannot override `final`, `static`, or `private` methods
- Resolved at runtime (Dynamic Method Dispatch)

### 4. Abstraction

**Definition:** Hiding complex implementation details and showing only essential features.

#### A) Abstract Classes

```java
// Abstract class - cannot be instantiated
public abstract class Vehicle {
    protected String brand;
    protected int year;
    
    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }
    
    // Abstract method - no implementation
    public abstract void start();
    public abstract void stop();
    public abstract double calculateFuelEfficiency();
    
    // Concrete method - has implementation
    public void displayInfo() {
        System.out.println(year + " " + brand);
    }
    
    // Concrete method
    public String getBrand() {
        return brand;
    }
}

// Concrete class must implement all abstract methods
public class Car extends Vehicle {
    private int numberOfDoors;
    
    public Car(String brand, int year, int numberOfDoors) {
        super(brand, year);
        this.numberOfDoors = numberOfDoors;
    }
    
    @Override
    public void start() {
        System.out.println("Car engine starting with key");
    }
    
    @Override
    public void stop() {
        System.out.println("Car engine stopping");
    }
    
    @Override
    public double calculateFuelEfficiency() {
        return 15.5; // km per liter
    }
}

public class Motorcycle extends Vehicle {
    private boolean hasSidecar;
    
    public Motorcycle(String brand, int year, boolean hasSidecar) {
        super(brand, year);
        this.hasSidecar = hasSidecar;
    }
    
    @Override
    public void start() {
        System.out.println("Motorcycle starting with kick/button");
    }
    
    @Override
    public void stop() {
        System.out.println("Motorcycle engine stopping");
    }
    
    @Override
    public double calculateFuelEfficiency() {
        return 35.0; // km per liter
    }
}

// Usage
// Vehicle v = new Vehicle("Generic", 2024);  ❌ Cannot instantiate abstract class
Vehicle car = new Car("Toyota", 2024, 4);
Vehicle bike = new Motorcycle("Honda", 2023, false);

car.start();   // "Car engine starting with key"
bike.start();  // "Motorcycle starting with kick/button"
```

**Abstract Class Characteristics:**
- ✅ Can have abstract methods (without body)
- ✅ Can have concrete methods (with body)
- ✅ Can have constructors
- ✅ Can have instance variables
- ✅ Can have static methods
- ❌ Cannot be instantiated directly
- 🔸 Use when classes share common code and structure

#### B) Interfaces

```java
// Interface - 100% abstraction (before Java 8)
public interface Drawable {
    // All methods are public abstract by default
    void draw();
    void resize(int width, int height);
    
    // Constant (public static final by default)
    int MAX_SIZE = 1000;
}

public interface Colorable {
    void setColor(String color);
    String getColor();
}

// Class implementing multiple interfaces
public class Circle implements Drawable, Colorable {
    private int radius;
    private int x, y;
    private String color;
    
    public Circle(int radius, int x, int y) {
        this.radius = radius;
        this.x = x;
        this.y = y;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing circle at (" + x + "," + y + ") with radius " + radius);
    }
    
    @Override
    public void resize(int width, int height) {
        this.radius = width / 2;
    }
    
    @Override
    public void setColor(String color) {
        this.color = color;
    }
    
    @Override
    public String getColor() {
        return color;
    }
}

// Java 8+ Interface with default and static methods
public interface PaymentProcessor {
    // Abstract method
    void processPayment(double amount);
    
    // Default method - provides default implementation
    default void printReceipt(double amount) {
        System.out.println("Receipt: Payment of $" + amount + " processed");
    }
    
    // Static method
    static void validateAmount(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
    }
}

public class CreditCardProcessor implements PaymentProcessor {
    @Override
    public void processPayment(double amount) {
        PaymentProcessor.validateAmount(amount);  // Call static method
        System.out.println("Processing credit card payment: $" + amount);
    }
    
    // Can use default printReceipt() or override it
}

// Usage
PaymentProcessor processor = new CreditCardProcessor();
processor.processPayment(100.0);
processor.printReceipt(100.0);  // Uses default implementation
```

**Abstract Class vs Interface:**

| Feature | Abstract Class | Interface |
|---------|---------------|-----------|
| **Inheritance** | Single (extends one) | Multiple (implements many) |
| **Methods** | Abstract + Concrete | Abstract (+ default/static in Java 8+) |
| **Variables** | Any type | public static final only |
| **Constructor** | Yes | No |
| **Access Modifiers** | Any | public only (methods) |
| **When to Use** | IS-A relationship, shared code | HAS-A capability, contract |

**Example Decision:**
```java
// Abstract class: Common implementation
abstract class Animal { 
    protected String name;
    public void eat() { /* common code */ }
    public abstract void makeSound();
}

// Interface: Capability/contract
interface Swimmable { 
    void swim();
}

interface Flyable {
    void fly();
}

// Duck IS-A Animal, CAN swim, CAN fly
class Duck extends Animal implements Swimmable, Flyable {
    @Override
    public void makeSound() { System.out.println("Quack"); }
    
    @Override
    public void swim() { System.out.println("Duck swimming"); }
    
    @Override
    public void fly() { System.out.println("Duck flying"); }
}
```

---

# Data Types & Variables

## Primitive Data Types

Java has 8 primitive data types:

```java
// 1. Integer Types
byte myByte = 127;           // 8-bit: -128 to 127
short myShort = 32000;       // 16-bit: -32,768 to 32,767
int myInt = 2147483647;      // 32-bit: -2^31 to 2^31-1
long myLong = 9223372036854775807L;  // 64-bit: -2^63 to 2^63-1

// 2. Floating-Point Types
float myFloat = 3.14f;       // 32-bit: ~6-7 decimal digits
double myDouble = 3.14159;   // 64-bit: ~15 decimal digits (default)

// 3. Character Type
char myChar = 'A';           // 16-bit: 0 to 65,535 (Unicode)
char unicode = 'A';     // Unicode for 'A'

// 4. Boolean Type
boolean isTrue = true;       // true or false
boolean isFalse = false;
```

**Memory Size Diagram:**

```
┌────────────────────────────────────┐
│  PRIMITIVE TYPES SIZE              │
├────────────────────────────────────┤
│  byte    ▓ (1 byte)                │
│  short   ▓▓ (2 bytes)              │
│  char    ▓▓ (2 bytes)              │
│  int     ▓▓▓▓ (4 bytes)            │
│  float   ▓▓▓▓ (4 bytes)            │
│  long    ▓▓▓▓▓▓▓▓ (8 bytes)        │
│  double  ▓▓▓▓▓▓▓▓ (8 bytes)        │
│  boolean Implementation dependent   │
└────────────────────────────────────┘
```

## Reference Types

```java
// String (most common reference type)
String name = "John";
String greeting = new String("Hello");

// Arrays
int[] numbers = {1, 2, 3, 4, 5};
String[] names = new String[10];

// Objects
BankAccount account = new BankAccount();
List<String> list = new ArrayList<>();

// null reference
String nullString = null;
```

**Primitive vs Reference:**

```
┌──────────────────────────────────────────────────┐
│  PRIMITIVE                                       │
├──────────────────────────────────────────────────┤
│  int x = 10;                                     │
│                                                  │
│  STACK:                                          │
│  ┌─────┬──────┐                                  │
│  │  x  │  10  │  ← Actual value stored           │
│  └─────┴──────┘                                  │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│  REFERENCE                                       │
├──────────────────────────────────────────────────┤
│  String str = "Hello";                           │
│                                                  │
│  STACK:              HEAP:                       │
│  ┌─────┬──────┐    ┌────────────┐                │
│  │ str │ 0x100│───→│ "Hello"    │                │
│  └─────┴──────┘    └────────────┘                │
│         ↑                                        │
│      Reference (address)                         │
└──────────────────────────────────────────────────┘
```

## Type Casting

### Implicit Casting (Widening - Automatic)

```java
// Smaller type → Larger type (no data loss)
byte b = 10;
int i = b;         // byte → int (automatic)
long l = i;        // int → long (automatic)
float f = l;       // long → float (automatic)
double d = f;      // float → double (automatic)

// Hierarchy: byte → short → int → long → float → double
//                   char →
```

### Explicit Casting (Narrowing - Manual)

```java
// Larger type → Smaller type (potential data loss)
double d = 100.75;
int i = (int) d;              // 100 (decimal part lost)

long l = 1000L;
int i2 = (int) l;             // May lose data if l > Integer.MAX_VALUE

float f = 10.5f;
int i3 = (int) f;             // 10

// Dangerous casting example
int largeValue = 130;
byte b = (byte) largeValue;   // -126 (overflow!)
```

## Variable Types

### 1. Instance Variables (Non-static)

```java
public class Employee {
    // Instance variables - each object has its own copy
    private String name;
    private int age;
    private double salary;
    
    public Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }
}

Employee emp1 = new Employee("Alice", 30, 50000);
Employee emp2 = new Employee("Bob", 35, 60000);
// emp1.name and emp2.name are separate
```

### 2. Static Variables (Class Variables)

```java
public class Counter {
    // Static variable - shared across all instances
    private static int count = 0;
    private int instanceId;
    
    public Counter() {
        count++;  // Increment shared counter
        this.instanceId = count;
    }
    
    public static int getCount() {
        return count;
    }
}

Counter c1 = new Counter();  // count = 1
Counter c2 = new Counter();  // count = 2
Counter c3 = new Counter();  // count = 3
System.out.println(Counter.getCount());  // 3
```

### 3. Local Variables

```java
public void calculateSum() {
    // Local variables - exist only within method
    int a = 10;
    int b = 20;
    int sum = a + b;
    // a, b, sum are destroyed when method ends
}
```

### 4. Parameters

```java
public int add(int x, int y) {  // x and y are parameters
    return x + y;
}
```

## Final Variables

```java
// Final variable - cannot be reassigned
final int MAX_SIZE = 100;
// MAX_SIZE = 200;  ❌ Compilation error

// Final reference - reference cannot change, but object can
final List<String> list = new ArrayList<>();
list.add("Hello");     // ✅ OK - modifying object
// list = new ArrayList<>();  ❌ Cannot reassign reference

// Final class - cannot be extended
final class ImmutableClass {
    private final String value;
    
    public ImmutableClass(String value) {
        this.value = value;
    }
}

// Final method - cannot be overridden
public class Parent {
    public final void cannotOverride() {
        System.out.println("This cannot be overridden");
    }
}
```

---

# Control Flow

## Conditional Statements

### 1. if-else Statement

```java
int score = 85;

if (score >= 90) {
    System.out.println("Grade: A");
} else if (score >= 80) {
    System.out.println("Grade: B");
} else if (score >= 70) {
    System.out.println("Grade: C");
} else if (score >= 60) {
    System.out.println("Grade: D");
} else {
    System.out.println("Grade: F");
}

// Ternary operator (shorthand)
String result = (score >= 60) ? "Pass" : "Fail";
```

### 2. switch Statement

```java
// Traditional switch
int day = 3;
String dayName;

switch (day) {
    case 1:
        dayName = "Monday";
        break;
    case 2:
        dayName = "Tuesday";
        break;
    case 3:
        dayName = "Wednesday";
        break;
    case 4:
        dayName = "Thursday";
        break;
    case 5:
        dayName = "Friday";
        break;
    case 6:
    case 7:
        dayName = "Weekend";
        break;
    default:
        dayName = "Invalid day";
}

// Java 12+ Enhanced Switch (Switch Expression)
String dayName2 = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    case 4 -> "Thursday";
    case 5 -> "Friday";
    case 6, 7 -> "Weekend";
    default -> "Invalid day";
};

// Switch with yield (Java 13+)
String result = switch (day) {
    case 1, 2, 3, 4, 5 -> {
        System.out.println("Weekday");
        yield "Work day";
    }
    case 6, 7 -> {
        System.out.println("Weekend");
        yield "Rest day";
    }
    default -> "Invalid";
};
```

## Loops

### 1. for Loop

```java
// Traditional for loop
for (int i = 0; i < 5; i++) {
    System.out.println("Count: " + i);
}

// Nested for loop
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        System.out.print(i * j + " ");
    }
    System.out.println();
}
// Output:
// 1 2 3
// 2 4 6
// 3 6 9

// Enhanced for loop (for-each)
int[] numbers = {1, 2, 3, 4, 5};
for (int num : numbers) {
    System.out.println(num);
}

List<String> names = Arrays.asList("Alice", "Bob", "Carol");
for (String name : names) {
    System.out.println(name);
}
```

### 2. while Loop

```java
int count = 0;
while (count < 5) {
    System.out.println("Count: " + count);
    count++;
}

// Reading until condition
Scanner scanner = new Scanner(System.in);
String input = "";
while (!input.equals("quit")) {
    System.out.print("Enter command (quit to exit): ");
    input = scanner.nextLine();
}
```

### 3. do-while Loop

```java
// Executes at least once
int num = 0;
do {
    System.out.println("Number: " + num);
    num++;
} while (num < 5);

// Menu example
int choice;
do {
    System.out.println("1. Add");
    System.out.println("2. Delete");
    System.out.println("3. Exit");
    choice = scanner.nextInt();
} while (choice != 3);
```

### 4. Loop Control

```java
// break - exit loop
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;  // Exit loop when i is 5
    }
    System.out.println(i);  // Prints 0,1,2,3,4
}

// continue - skip current iteration
for (int i = 0; i < 5; i++) {
    if (i == 2) {
        continue;  // Skip when i is 2
    }
    System.out.println(i);  // Prints 0,1,3,4
}

// Labeled break (for nested loops)
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) {
            break outer;  // Break from outer loop
        }
        System.out.println(i + "," + j);
    }
}
```

---

# Methods & Constructors

## Methods

### Method Structure

```java
public class Calculator {
    // accessModifier returnType methodName(parameters) {
    //     method body
    //     return value;
    // }
    
    public int add(int a, int b) {
        return a + b;
    }
    
    // Method with no return value
    public void printMessage(String message) {
        System.out.println(message);
    }
    
    // Method with no parameters
    public String getMessage() {
        return "Hello";
    }
    
    // Static method - called on class, not instance
    public static double calculateTax(double amount) {
        return amount * 0.18;
    }
}

// Usage
Calculator calc = new Calculator();
int sum = calc.add(5, 3);
calc.printMessage("Hello");
double tax = Calculator.calculateTax(100);  // Static method
```

### Method Overloading

```java
public class MathUtils {
    // Same name, different parameters
    
    public int multiply(int a, int b) {
        return a * b;
    }
    
    public double multiply(double a, double b) {
        return a * b;
    }
    
    public int multiply(int a, int b, int c) {
        return a * b * c;
    }
    
    // Varargs - variable number of arguments
    public int sum(int... numbers) {
        int total = 0;
        for (int num : numbers) {
            total += num;
        }
        return total;
    }
}

// Usage
MathUtils math = new MathUtils();
math.sum(1, 2);           // 3
math.sum(1, 2, 3, 4, 5);  // 15
math.sum();               // 0
```

### Pass by Value

```java
public class Demo {
    // Primitives are passed by value (copy)
    public void modifyPrimitive(int x) {
        x = x * 2;
        System.out.println("Inside method: " + x);
    }
    
    // References are passed by value (copy of reference)
    public void modifyObject(StringBuilder sb) {
        sb.append(" World");  // Modifies the object
        System.out.println("Inside method: " + sb);
    }
    
    public void reassignObject(StringBuilder sb) {
        sb = new StringBuilder("New");  // Local reference changed
        System.out.println("Inside method: " + sb);
    }
    
    public static void main(String[] args) {
        Demo demo = new Demo();
        
        // Primitive
        int num = 10;
        demo.modifyPrimitive(num);
        System.out.println("After method: " + num);  // Still 10
        
        // Object
        StringBuilder builder = new StringBuilder("Hello");
        demo.modifyObject(builder);
        System.out.println("After method: " + builder);  // "Hello World"
        
        demo.reassignObject(builder);
        System.out.println("After method: " + builder);  // Still "Hello World"
    }
}
```

## Constructors

### Constructor Types

```java
public class Employee {
    private String name;
    private int age;
    private double salary;
    
    // 1. Default Constructor (provided by Java if no constructor defined)
    // public Employee() { }
    
    // 2. No-arg Constructor
    public Employee() {
        this.name = "Unknown";
        this.age = 0;
        this.salary = 0.0;
    }
    
    // 3. Parameterized Constructor
    public Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }
    
    // 4. Constructor with partial parameters
    public Employee(String name, int age) {
        this.name = name;
        this.age = age;
        this.salary = 30000.0;  // Default value
    }
    
    // 5. Copy Constructor
    public Employee(Employee other) {
        this.name = other.name;
        this.age = other.age;
        this.salary = other.salary;
    }
}

// Usage
Employee emp1 = new Employee();                      // No-arg
Employee emp2 = new Employee("Alice", 30, 50000);    // Parameterized
Employee emp3 = new Employee("Bob", 25);             // Partial
Employee emp4 = new Employee(emp2);                  // Copy
```

### Constructor Chaining

```java
public class Rectangle {
    private int width;
    private int height;
    private String color;
    
    // Constructor 1
    public Rectangle() {
        this(10, 5);  // Call constructor 2
    }
    
    // Constructor 2
    public Rectangle(int width, int height) {
        this(width, height, "White");  // Call constructor 3
    }
    
    // Constructor 3 - main constructor
    public Rectangle(int width, int height, String color) {
        this.width = width;
        this.height = height;
        this.color = color;
    }
}

// Inheritance with constructors
public class Person {
    private String name;
    
    public Person(String name) {
        this.name = name;
    }
}

public class Student extends Person {
    private String studentId;
    
    public Student(String name, String studentId) {
        super(name);  // Must call parent constructor first
        this.studentId = studentId;
    }
}
```

**Key Constructor Rules:**
- ✅ Same name as class
- ✅ No return type (not even void)
- ✅ Can be overloaded
- ✅ `this()` must be first statement in constructor
- ✅ `super()` must be first statement in constructor
- ❌ Cannot be abstract, static, final, or synchronized

---

# Exception Handling

## Exception Hierarchy

```
                    Throwable
                        │
        ┌───────────────┴───────────────┐
        │                               │
     Error                          Exception
        │                               │
  OutOfMemoryError          ┌───────────┴────────────┐
  StackOverflowError        │                        │
                   RuntimeException           Checked Exceptions
                            │                        │
                   NullPointerException      IOException
                   ArithmeticException       SQLException
                   IndexOutOfBoundsException FileNotFoundException
                   IllegalArgumentException  ClassNotFoundException
```

**Checked vs Unchecked Exceptions:**

| Type | Description | Must Handle? | Examples |
|------|-------------|--------------|----------|
| **Checked** | Compile-time exceptions | Yes (try-catch or throws) | IOException, SQLException |
| **Unchecked** | Runtime exceptions | Optional | NullPointerException, ArithmeticException |
| **Error** | Serious system errors | Cannot handle | OutOfMemoryError |

## Try-Catch-Finally

### Basic Exception Handling

```java
public class ExceptionDemo {
    public static void main(String[] args) {
        try {
            // Code that may throw exception
            int result = 10 / 0;  // ArithmeticException
            System.out.println("Result: " + result);
        } catch (ArithmeticException e) {
            // Handle specific exception
            System.out.println("Cannot divide by zero!");
            System.out.println("Error: " + e.getMessage());
        } finally {
            // Always executes (even if exception occurs)
            System.out.println("Finally block executed");
        }
    }
}
```

### Multiple Catch Blocks

```java
public void processFile(String filename) {
    try {
        // Open file
        FileReader file = new FileReader(filename);
        
        // Read data
        int data = file.read();
        
        // Process
        int result = 100 / data;
        
    } catch (FileNotFoundException e) {
        System.out.println("File not found: " + filename);
    } catch (IOException e) {
        System.out.println("Error reading file: " + e.getMessage());
    } catch (ArithmeticException e) {
        System.out.println("Division by zero error");
    } catch (Exception e) {
        // Catch all other exceptions
        System.out.println("An error occurred: " + e.getMessage());
    } finally {
        System.out.println("Cleanup code here");
    }
}

// Java 7+ Multi-catch
try {
    // Code
} catch (IOException | SQLException e) {
    System.out.println("Database or IO error: " + e.getMessage());
}
```

### Try-with-Resources (Java 7+)

```java
// Automatic resource management
// Resource must implement AutoCloseable interface

// Old way
BufferedReader reader = null;
try {
    reader = new BufferedReader(new FileReader("file.txt"));
    String line = reader.readLine();
    System.out.println(line);
} catch (IOException e) {
    e.printStackTrace();
} finally {
    if (reader != null) {
        try {
            reader.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

// New way with try-with-resources
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    String line = reader.readLine();
    System.out.println(line);
} catch (IOException e) {
    e.printStackTrace();
}
// reader.close() automatically called

// Multiple resources
try (FileInputStream fis = new FileInputStream("input.txt");
     FileOutputStream fos = new FileOutputStream("output.txt");
     BufferedReader br = new BufferedReader(new InputStreamReader(fis))) {
    
    String line;
    while ((line = br.readLine()) != null) {
        fos.write(line.getBytes());
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

## Throwing Exceptions

### throw Statement

```java
public class BankAccount {
    private double balance;
    
    public void withdraw(double amount) {
        if (amount <= 0) {
            // Throw unchecked exception
            throw new IllegalArgumentException("Amount must be positive");
        }
        
        if (amount > balance) {
            // Throw custom exception
            throw new InsufficientFundsException("Insufficient balance");
        }
        
        balance -= amount;
    }
    
    // Method declares it throws checked exception
    public void transfer(BankAccount target, double amount) throws SQLException {
        // Database operation
        Connection conn = DriverManager.getConnection("...");
        // ... may throw SQLException
    }
}
```

### throws Clause

```java
// Checked exception must be declared or caught
public void readFile(String filename) throws IOException {
    FileReader file = new FileReader(filename);
    // IOException is checked, so either:
    // 1. Handle with try-catch, OR
    // 2. Declare with throws (propagate to caller)
}

// Multiple exceptions
public void processData() throws IOException, SQLException {
    readFile("data.txt");
    queryDatabase();
}

// Caller must handle
public void main() {
    try {
        processData();
    } catch (IOException e) {
        System.out.println("IO Error");
    } catch (SQLException e) {
        System.out.println("Database Error");
    }
}
```

## Custom Exceptions

```java
// Custom checked exception (extends Exception)
public class InsufficientFundsException extends Exception {
    private double amount;
    
    public InsufficientFundsException(String message) {
        super(message);
    }
    
    public InsufficientFundsException(String message, double amount) {
        super(message);
        this.amount = amount;
    }
    
    public double getAmount() {
        return amount;
    }
}

// Custom unchecked exception (extends RuntimeException)
public class InvalidUserException extends RuntimeException {
    public InvalidUserException(String message) {
        super(message);
    }
    
    public InvalidUserException(String message, Throwable cause) {
        super(message, cause);
    }
}

// Usage
public class BankAccount {
    private double balance;
    
    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(
                "Cannot withdraw $" + amount + ", balance is $" + balance,
                amount
            );
        }
        balance -= amount;
    }
}

// Calling code
try {
    account.withdraw(500);
} catch (InsufficientFundsException e) {
    System.out.println("Error: " + e.getMessage());
    System.out.println("Shortfall: $" + e.getAmount());
    e.printStackTrace();
}
```

**Best Practices:**
- ✅ Use checked exceptions for recoverable conditions
- ✅ Use unchecked exceptions for programming errors
- ✅ Always include meaningful error messages
- ✅ Document exceptions in Javadoc with @throws
- ✅ Don't swallow exceptions (empty catch blocks)
- ✅ Log exceptions before re-throwing
- ❌ Don't use exceptions for control flow

---

# Collections Framework

## Collection Hierarchy

```
                    Collection<E>
                         │
        ┌────────────────┼────────────────┐
        │                │                │
     List<E>          Set<E>          Queue<E>
        │                │                │
    ArrayList        HashSet          PriorityQueue
    LinkedList       TreeSet          LinkedList
    Vector           LinkedHashSet    ArrayDeque

                    Map<K,V> (separate hierarchy)
                         │
        ┌────────────────┼────────────────┐
        │                │                │
    HashMap          TreeMap         LinkedHashMap
    Hashtable        
```

## List Interface

**Characteristics:**
- ✅ Ordered collection (insertion order)
- ✅ Allows duplicates
- ✅ Index-based access

### ArrayList

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListDemo {
    public static void main(String[] args) {
        // Creating ArrayList
        List<String> fruits = new ArrayList<>();
        
        // Adding elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Orange");
        fruits.add("Apple");  // Duplicates allowed
        
        // Adding at specific index
        fruits.add(1, "Mango");
        
        // Size
        System.out.println("Size: " + fruits.size());  // 5
        
        // Accessing elements
        String first = fruits.get(0);  // "Apple"
        
        // Updating
        fruits.set(2, "Grapes");
        
        // Checking existence
        boolean hasApple = fruits.contains("Apple");  // true
        
        // Finding index
        int index = fruits.indexOf("Apple");  // 0
        int lastIndex = fruits.lastIndexOf("Apple");  // 4
        
        // Removing
        fruits.remove("Banana");        // Remove by value
        fruits.remove(0);               // Remove by index
        
        // Iterating
        for (String fruit : fruits) {
            System.out.println(fruit);
        }
        
        // Using Iterator
        Iterator<String> iterator = fruits.iterator();
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println(fruit);
        }
        
        // Clearing
        fruits.clear();
        
        // Check if empty
        boolean isEmpty = fruits.isEmpty();  // true
    }
}
```

**ArrayList Performance:**
- Get by index: O(1)
- Add at end: O(1) amortized
- Add at beginning/middle: O(n)
- Remove: O(n)
- Contains: O(n)

### LinkedList

```java
import java.util.LinkedList;

public class LinkedListDemo {
    public static void main(String[] args) {
        LinkedList<String> list = new LinkedList<>();
        
        // Add elements
        list.add("A");
        list.add("B");
        list.add("C");
        
        // Add at first/last
        list.addFirst("Start");
        list.addLast("End");
        
        // Get first/last
        String first = list.getFirst();  // "Start"
        String last = list.getLast();    // "End"
        
        // Remove first/last
        list.removeFirst();
        list.removeLast();
        
        // Poll (remove and return, null if empty)
        String element = list.poll();
        
        // Peek (return without removing, null if empty)
        String head = list.peek();
        
        // Use as Stack
        list.push("Top");        // Add to front
        String popped = list.pop();  // Remove from front
        
        // Use as Queue
        list.offer("Element");   // Add to rear
        String polled = list.poll();  // Remove from front
    }
}
```

**LinkedList Performance:**
- Get by index: O(n)
- Add at beginning/end: O(1)
- Add at middle: O(n)
- Remove at beginning/end: O(1)
- Contains: O(n)

**ArrayList vs LinkedList:**

| Operation | ArrayList | LinkedList |
|-----------|-----------|------------|
| Random access | Fast O(1) | Slow O(n) |
| Insert/Delete at beginning | Slow O(n) | Fast O(1) |
| Insert/Delete at end | Fast O(1) | Fast O(1) |
| Memory | Less overhead | More overhead (nodes) |
| Use when | Random access, iteration | Frequent insert/delete at ends |

## Set Interface

**Characteristics:**
- ❌ No duplicates
- ❌ No guaranteed order (except TreeSet, LinkedHashSet)

### HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class HashSetDemo {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();
        
        // Adding elements
        set.add("Apple");
        set.add("Banana");
        set.add("Orange");
        set.add("Apple");  // Duplicate - not added
        
        System.out.println(set.size());  // 3 (not 4)
        
        // Contains
        boolean hasApple = set.contains("Apple");  // true
        
        // Remove
        set.remove("Banana");
        
        // Iteration (no guaranteed order)
        for (String item : set) {
            System.out.println(item);
        }
        
        // Set operations
        Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4));
        Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4, 5, 6));
        
        // Union
        Set<Integer> union = new HashSet<>(set1);
        union.addAll(set2);  // {1, 2, 3, 4, 5, 6}
        
        // Intersection
        Set<Integer> intersection = new HashSet<>(set1);
        intersection.retainAll(set2);  // {3, 4}
        
        // Difference
        Set<Integer> difference = new HashSet<>(set1);
        difference.removeAll(set2);  // {1, 2}
    }
}
```

**HashSet Performance:**
- Add: O(1)
- Remove: O(1)
- Contains: O(1)
- Iteration: O(n)

### TreeSet

```java
import java.util.TreeSet;

public class TreeSetDemo {
    public static void main(String[] args) {
        // Elements sorted in natural order
        TreeSet<Integer> numbers = new TreeSet<>();
        numbers.add(5);
        numbers.add(2);
        numbers.add(8);
        numbers.add(1);
        
        System.out.println(numbers);  // [1, 2, 5, 8] - sorted
        
        // NavigableSet methods
        System.out.println(numbers.first());     // 1
        System.out.println(numbers.last());      // 8
        System.out.println(numbers.lower(5));    // 2 (less than 5)
        System.out.println(numbers.higher(5));   // 8 (greater than 5)
        System.out.println(numbers.floor(4));    // 2 (≤ 4)
        System.out.println(numbers.ceiling(4));  // 5 (≥ 4)
        
        // Range views
        Set<Integer> subset = numbers.subSet(2, 8);  // [2, 5]
        Set<Integer> headSet = numbers.headSet(5);   // [1, 2]
        Set<Integer> tailSet = numbers.tailSet(5);   // [5, 8]
        
        // Reverse order
        TreeSet<Integer> descending = (TreeSet<Integer>) numbers.descendingSet();
        System.out.println(descending);  // [8, 5, 2, 1]
        
        // Custom comparator
        TreeSet<String> strings = new TreeSet<>(Comparator.reverseOrder());
        strings.add("Apple");
        strings.add("Banana");
        strings.add("Cherry");
        System.out.println(strings);  // [Cherry, Banana, Apple]
    }
}
```

**TreeSet Performance:**
- Add: O(log n)
- Remove: O(log n)
- Contains: O(log n)

### LinkedHashSet

```java
import java.util.LinkedHashSet;

public class LinkedHashSetDemo {
    public static void main(String[] args) {
        // Maintains insertion order
        LinkedHashSet<String> set = new LinkedHashSet<>();
        set.add("Apple");
        set.add("Banana");
        set.add("Orange");
        set.add("Apple");  // Duplicate - not added
        
        // Iteration in insertion order
        for (String item : set) {
            System.out.println(item);
        }
        // Output: Apple, Banana, Orange (in order added)
    }
}
```

## Map Interface

**Characteristics:**
- Key-value pairs
- Keys are unique
- Each key maps to one value

### HashMap

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapDemo {
    public static void main(String[] args) {
        Map<String, Integer> ages = new HashMap<>();
        
        // Adding entries
        ages.put("Alice", 30);
        ages.put("Bob", 25);
        ages.put("Carol", 35);
        ages.put("Alice", 31);  // Updates existing key
        
        // Getting values
        int aliceAge = ages.get("Alice");  // 31
        int defaultAge = ages.getOrDefault("David", 0);  // 0
        
        // Checking
        boolean hasAlice = ages.containsKey("Alice");  // true
        boolean hasAge30 = ages.containsValue(30);     // false
        
        // Removing
        ages.remove("Bob");
        ages.remove("Carol", 35);  // Remove only if value matches
        
        // Size
        int size = ages.size();
        
        // Iterating over entries
        for (Map.Entry<String, Integer> entry : ages.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
        
        // Iterating over keys
        for (String name : ages.keySet()) {
            System.out.println(name);
        }
        
        // Iterating over values
        for (Integer age : ages.values()) {
            System.out.println(age);
        }
        
        // Java 8+ methods
        ages.putIfAbsent("David", 28);  // Add only if key doesn't exist
        
        ages.computeIfAbsent("Eve", k -> 25);  // Compute value if absent
        
        ages.merge("Alice", 1, (oldVal, newVal) -> oldVal + newVal);  // Merge values
        
        ages.forEach((name, age) -> System.out.println(name + " is " + age));
    }
}
```

**Common HashMap Patterns:**

```java
// Counting frequency
Map<String, Integer> frequency = new HashMap<>();
String[] words = {"apple", "banana", "apple", "cherry", "banana"};

for (String word : words) {
    frequency.put(word, frequency.getOrDefault(word, 0) + 1);
}
// {apple=2, banana=2, cherry=1}

// Grouping
Map<String, List<String>> groups = new HashMap<>();
String[] items = {"apple", "apricot", "banana", "blueberry"};

for (String item : items) {
    String firstLetter = item.substring(0, 1);
    groups.computeIfAbsent(firstLetter, k -> new ArrayList<>()).add(item);
}
// {a=[apple, apricot], b=[banana, blueberry]}
```

**HashMap Performance:**
- Put: O(1)
- Get: O(1)
- Remove: O(1)
- ContainsKey: O(1)

### TreeMap

```java
import java.util.TreeMap;

public class TreeMapDemo {
    public static void main(String[] args) {
        // Keys sorted in natural order
        TreeMap<String, Integer> map = new TreeMap<>();
        map.put("Charlie", 35);
        map.put("Alice", 30);
        map.put("Bob", 25);
        
        System.out.println(map);  // {Alice=30, Bob=25, Charlie=35} - sorted by key
        
        // NavigableMap methods
        System.out.println(map.firstKey());     // "Alice"
        System.out.println(map.lastKey());      // "Charlie"
        System.out.println(map.lowerKey("Bob"));   // "Alice"
        System.out.println(map.higherKey("Bob"));  // "Charlie"
        
        // Range views
        Map<String, Integer> subMap = map.subMap("Alice", "Charlie");
        Map<String, Integer> headMap = map.headMap("Bob");
        Map<String, Integer> tailMap = map.tailMap("Bob");
    }
}
```

### LinkedHashMap

```java
import java.util.LinkedHashMap;

public class LinkedHashMapDemo {
    public static void main(String[] args) {
        // Maintains insertion order
        Map<String, Integer> map = new LinkedHashMap<>();
        map.put("First", 1);
        map.put("Second", 2);
        map.put("Third", 3);
        
        // Iteration in insertion order
        for (String key : map.keySet()) {
            System.out.println(key);  // First, Second, Third
        }
        
        // LRU Cache implementation
        int capacity = 3;
        Map<Integer, String> lruCache = new LinkedHashMap<Integer, String>(
            capacity, 0.75f, true  // true = access order (not insertion order)
        ) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<Integer, String> eldest) {
                return size() > capacity;
            }
        };
        
        lruCache.put(1, "One");
        lruCache.put(2, "Two");
        lruCache.put(3, "Three");
        lruCache.get(1);  // Access 1
        lruCache.put(4, "Four");  // Evicts 2 (least recently used)
        System.out.println(lruCache);  // {3=Three, 1=One, 4=Four}
    }
}
```

## Queue Interface

### PriorityQueue

```java
import java.util.PriorityQueue;

public class PriorityQueueDemo {
    public static void main(String[] args) {
        // Min heap (natural ordering)
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        minHeap.offer(5);
        minHeap.offer(2);
        minHeap.offer(8);
        minHeap.offer(1);
        
        System.out.println(minHeap.poll());  // 1
        System.out.println(minHeap.poll());  // 2
        System.out.println(minHeap.poll());  // 5
        
        // Max heap (reverse order)
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        maxHeap.offer(5);
        maxHeap.offer(2);
        maxHeap.offer(8);
        
        System.out.println(maxHeap.poll());  // 8
        System.out.println(maxHeap.poll());  // 5
        
        // Custom objects with comparator
        PriorityQueue<Task> tasks = new PriorityQueue<>(
            Comparator.comparingInt(Task::getPriority)
        );
        tasks.offer(new Task("Low priority", 3));
        tasks.offer(new Task("High priority", 1));
        tasks.offer(new Task("Medium priority", 2));
        
        while (!tasks.isEmpty()) {
            System.out.println(tasks.poll().getName());
        }
        // Output: High priority, Medium priority, Low priority
    }
}

class Task {
    private String name;
    private int priority;
    
    public Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
    
    public String getName() { return name; }
    public int getPriority() { return priority; }
}
```

### ArrayDeque

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class ArrayDequeDemo {
    public static void main(String[] args) {
        Deque<String> deque = new ArrayDeque<>();
        
        // Add elements
        deque.addFirst("A");
        deque.addLast("B");
        deque.offerFirst("Start");
        deque.offerLast("End");
        
        // Get elements
        String first = deque.getFirst();
        String last = deque.getLast();
        String peekFirst = deque.peekFirst();
        
        // Remove elements
        deque.removeFirst();
        deque.removeLast();
        deque.pollFirst();
        deque.pollLast();
        
        // Use as Stack
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(1);
        stack.push(2);
        stack.push(3);
        System.out.println(stack.pop());  // 3 (LIFO)
        
        // Use as Queue
        Deque<Integer> queue = new ArrayDeque<>();
        queue.offer(1);
        queue.offer(2);
        queue.offer(3);
        System.out.println(queue.poll());  // 1 (FIFO)
    }
}
```

## Collections Utility Class

```java
import java.util.Collections;
import java.util.Arrays;
import java.util.List;

public class CollectionsDemo {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>(Arrays.asList(5, 2, 8, 1, 9));
        
        // Sorting
        Collections.sort(numbers);  // [1, 2, 5, 8, 9]
        Collections.sort(numbers, Collections.reverseOrder());  // [9, 8, 5, 2, 1]
        
        // Searching (must be sorted first)
        Collections.sort(numbers);
        int index = Collections.binarySearch(numbers, 5);  // 2
        
        // Reverse
        Collections.reverse(numbers);  // [9, 8, 5, 2, 1]
        
        // Shuffle
        Collections.shuffle(numbers);  // Random order
        
        // Rotate
        Collections.rotate(numbers, 2);  // Rotate right by 2
        
        // Fill
        Collections.fill(numbers, 0);  // All elements = 0
        
        // Max/Min
        int max = Collections.max(numbers);
        int min = Collections.min(numbers);
        
        // Frequency
        List<String> words = Arrays.asList("a", "b", "a", "c", "a");
        int count = Collections.frequency(words, "a");  // 3
        
        // Immutable collections
        List<String> immutableList = Collections.unmodifiableList(numbers);
        // immutableList.add("x");  ❌ UnsupportedOperationException
        
        // Synchronized collections
        List<String> syncList = Collections.synchronizedList(new ArrayList<>());
        
        // Empty collections
        List<String> emptyList = Collections.emptyList();
        Set<String> emptySet = Collections.emptySet();
        Map<String, Integer> emptyMap = Collections.emptyMap();
        
        // Singleton
        List<String> singletonList = Collections.singletonList("only");
        Set<String> singletonSet = Collections.singleton("only");
    }
}
```

---

# Generics

## Why Generics?

**Without Generics:**
```java
// Before Java 5
List list = new ArrayList();
list.add("Hello");
list.add(123);  // No compile-time check
String str = (String) list.get(0);  // Manual casting
String str2 = (String) list.get(1);  // Runtime ClassCastException!
```

**With Generics:**
```java
// Java 5+
List<String> list = new ArrayList<>();
list.add("Hello");
// list.add(123);  ❌ Compile-time error - type safety
String str = list.get(0);  // No casting needed
```

## Generic Classes

```java
// Generic class with type parameter T
public class Box<T> {
    private T content;
    
    public void set(T content) {
        this.content = content;
    }
    
    public T get() {
        return content;
    }
}

// Usage
Box<Integer> intBox = new Box<>();
intBox.set(123);
int value = intBox.get();  // No casting

Box<String> strBox = new Box<>();
strBox.set("Hello");
String text = strBox.get();

// Multiple type parameters
public class Pair<K, V> {
    private K key;
    private V value;
    
    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }
    
    public K getKey() { return key; }
    public V getValue() { return value; }
}

// Usage
Pair<String, Integer> pair = new Pair<>("Age", 30);
String key = pair.getKey();      // "Age"
Integer value = pair.getValue(); // 30
```

## Generic Methods

```java
public class Utils {
    // Generic method
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
    }
    
    // Generic method with return type
    public static <T> T getFirst(List<T> list) {
        if (list.isEmpty()) {
            return null;
        }
        return list.get(0);
    }
    
    // Generic method with bounded type
    public static <T extends Number> double sum(List<T> numbers) {
        double total = 0;
        for (T num : numbers) {
            total += num.doubleValue();
        }
        return total;
    }
}

// Usage
Integer[] intArray = {1, 2, 3, 4, 5};
String[] strArray = {"A", "B", "C"};

Utils.printArray(intArray);  // 1 2 3 4 5
Utils.printArray(strArray);  // A B C

List<String> names = Arrays.asList("Alice", "Bob");
String first = Utils.getFirst(names);  // "Alice"

List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
double total = Utils.sum(numbers);  // 15.0
```

## Bounded Type Parameters

### Upper Bounds (extends)

```java
// T must be Number or its subclass
public class Calculator<T extends Number> {
    private T number;
    
    public Calculator(T number) {
        this.number = number;
    }
    
    public double doubleValue() {
        return number.doubleValue();  // Can call Number methods
    }
}

// Usage
Calculator<Integer> intCalc = new Calculator<>(10);
Calculator<Double> doubleCalc = new Calculator<>(10.5);
// Calculator<String> strCalc = new Calculator<>("10");  ❌ String is not a Number

// Multiple bounds
public class MultiProcessor<T extends Number & Comparable<T>> {
    public T max(T a, T b) {
        return a.compareTo(b) > 0 ? a : b;
    }
}
```

### Lower Bounds (super)

```java
// Used with wildcards
public static void addNumbers(List<? super Integer> list) {
    list.add(1);
    list.add(2);
    list.add(3);
    // Can add Integer or its subclasses
}

// Usage
List<Number> numbers = new ArrayList<>();
List<Object> objects = new ArrayList<>();
addNumbers(numbers);  // ✅ Number is super of Integer
addNumbers(objects);  // ✅ Object is super of Integer
```

## Wildcards

### Unbounded Wildcard (?)

```java
// Can accept any type
public static void printList(List<?> list) {
    for (Object obj : list) {
        System.out.println(obj);
    }
}

// Usage
List<Integer> intList = Arrays.asList(1, 2, 3);
List<String> strList = Arrays.asList("A", "B", "C");
printList(intList);
printList(strList);
```

### Upper Bounded Wildcard (? extends)

```java
// Producer - reading from collection
public static double sumOfList(List<? extends Number> list) {
    double sum = 0;
    for (Number num : list) {
        sum += num.doubleValue();
    }
    return sum;
}

// Usage
List<Integer> integers = Arrays.asList(1, 2, 3);
List<Double> doubles = Arrays.asList(1.1, 2.2, 3.3);
System.out.println(sumOfList(integers));  // 6.0
System.out.println(sumOfList(doubles));   // 6.6

// Cannot add (producer only)
public static void cannotAdd(List<? extends Number> list) {
    // list.add(123);  ❌ Compile error
    Number num = list.get(0);  // ✅ Can read
}
```

### Lower Bounded Wildcard (? super)

```java
// Consumer - writing to collection
public static void addIntegers(List<? super Integer> list) {
    list.add(1);
    list.add(2);
    list.add(3);
    // Can add Integer or its subclasses
}

// Usage
List<Integer> integers = new ArrayList<>();
List<Number> numbers = new ArrayList<>();
List<Object> objects = new ArrayList<>();

addIntegers(integers);  // ✅
addIntegers(numbers);   // ✅
addIntegers(objects);   // ✅
```

**PECS Principle:**
- **Producer Extends:** Use `<? extends T>` when you only read (produce) from the collection
- **Consumer Super:** Use `<? super T>` when you only write (consume) to the collection

```java
// Copy from source (producer) to dest (consumer)
public static <T> void copy(List<? super T> dest, List<? extends T> source) {
    for (T item : source) {
        dest.add(item);
    }
}
```

## Type Erasure

```java
// Generic code (compile-time)
List<String> strings = new ArrayList<>();
List<Integer> integers = new ArrayList<>();

// After type erasure (runtime)
List strings = new ArrayList();  // Raw type
List integers = new ArrayList(); // Raw type

// Both are the same type at runtime
System.out.println(strings.getClass() == integers.getClass());  // true

// Cannot use primitive types
// List<int> list = new ArrayList<>();  ❌ Must use Integer
```

**Limitations due to Type Erasure:**
```java
// ❌ Cannot create instance of type parameter
public class Box<T> {
    // private T instance = new T();  ❌ Compile error
}

// ❌ Cannot create array of generic type
// T[] array = new T[10];  ❌ Compile error

// ❌ Cannot use in static context
public class Container<T> {
    // private static T value;  ❌ Static field cannot use type parameter
}

// ❌ Cannot use instanceof with generic type
// if (obj instanceof List<String>) { }  ❌ Compile error
if (obj instanceof List<?>) { }  // ✅ OK with wildcard
```

---

# Lambda Expressions & Functional Interfaces

## Functional Interfaces

A functional interface has exactly one abstract method.

### Common Functional Interfaces

```java
// 1. Predicate<T> - takes T, returns boolean
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}

// Usage
Predicate<Integer> isEven = num -> num % 2 == 0;
System.out.println(isEven.test(4));  // true
System.out.println(isEven.test(5));  // false

// 2. Function<T, R> - takes T, returns R
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);
}

// Usage
Function<String, Integer> stringLength = str -> str.length();
System.out.println(stringLength.apply("Hello"));  // 5

// 3. Consumer<T> - takes T, returns void
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}

// Usage
Consumer<String> printer = msg -> System.out.println(msg);
printer.accept("Hello World");

// 4. Supplier<T> - takes nothing, returns T
@FunctionalInterface
public interface Supplier<T> {
    T get();
}

// Usage
Supplier<Double> randomNumber = () -> Math.random();
System.out.println(randomNumber.get());

// 5. BiFunction<T, U, R> - takes T and U, returns R
@FunctionalInterface
public interface BiFunction<T, U, R> {
    R apply(T t, U u);
}

// Usage
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
System.out.println(add.apply(5, 3));  // 8

// 6. UnaryOperator<T> - takes T, returns T (specialization of Function)
@FunctionalInterface
public interface UnaryOperator<T> extends Function<T, T> {
}

// Usage
UnaryOperator<Integer> square = x -> x * x;
System.out.println(square.apply(5));  // 25

// 7. BinaryOperator<T> - takes two T, returns T (specialization of BiFunction)
@FunctionalInterface
public interface BinaryOperator<T> extends BiFunction<T, T, T> {
}

// Usage
BinaryOperator<Integer> multiply = (a, b) -> a * b;
System.out.println(multiply.apply(4, 5));  // 20
```

## Lambda Expression Syntax

```java
// Traditional anonymous class
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running");
    }
};

// Lambda expression
Runnable r2 = () -> System.out.println("Running");

// Lambda syntax variations
// No parameters
() -> System.out.println("Hello")

// One parameter (parentheses optional)
x -> x * 2
(x) -> x * 2

// Multiple parameters
(x, y) -> x + y

// Multiple statements (requires braces and return)
(x, y) -> {
    int sum = x + y;
    return sum * 2;
}

// With type declaration
(int x, int y) -> x + y
```

## Method References

```java
// 1. Static method reference
// ClassName::staticMethod
Function<String, Integer> parser1 = str -> Integer.parseInt(str);
Function<String, Integer> parser2 = Integer::parseInt;  // Method reference

// 2. Instance method reference on particular object
// object::instanceMethod
String prefix = "Hello, ";
Function<String, String> greeter1 = name -> prefix.concat(name);
Function<String, String> greeter2 = prefix::concat;  // Method reference

// 3. Instance method reference on arbitrary object of particular type
// ClassName::instanceMethod
Function<String, String> upper1 = str -> str.toUpperCase();
Function<String, String> upper2 = String::toUpperCase;  // Method reference

// 4. Constructor reference
// ClassName::new
Supplier<List<String>> listSupplier1 = () -> new ArrayList<>();
Supplier<List<String>> listSupplier2 = ArrayList::new;  // Constructor reference

Function<String, Integer> integerConstructor = Integer::new;

// Examples
List<String> names = Arrays.asList("Alice", "Bob", "Carol");

// Method reference examples
names.forEach(System.out::println);  // Print each name

List<String> upperNames = names.stream()
                               .map(String::toUpperCase)
                               .collect(Collectors.toList());

List<Integer> lengths = names.stream()
                             .map(String::length)
                             .collect(Collectors.toList());
```

## Custom Functional Interface

```java
@FunctionalInterface
public interface Calculator {
    int calculate(int a, int b);
    
    // Can have default methods
    default void printResult(int a, int b) {
        System.out.println("Result: " + calculate(a, b));
    }
    
    // Can have static methods
    static Calculator getAddCalculator() {
        return (a, b) -> a + b;
    }
}

// Usage
Calculator add = (a, b) -> a + b;
Calculator subtract = (a, b) -> a - b;
Calculator multiply = (a, b) -> a * b;

System.out.println(add.calculate(10, 5));       // 15
System.out.println(subtract.calculate(10, 5));  // 5
System.out.println(multiply.calculate(10, 5));  // 50

multiply.printResult(10, 5);  // "Result: 50"
```

## Practical Examples

### Sorting with Lambdas

```java
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

// Traditional comparator
Collections.sort(names, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.compareTo(b);
    }
});

// Lambda
Collections.sort(names, (a, b) -> a.compareTo(b));

// Method reference
Collections.sort(names, String::compareTo);

// Comparator methods
names.sort(Comparator.naturalOrder());
names.sort(Comparator.reverseOrder());
names.sort(Comparator.comparing(String::length));
names.sort(Comparator.comparing(String::length).reversed());

// Sorting objects
List<Person> people = Arrays.asList(
    new Person("Alice", 30),
    new Person("Bob", 25),
    new Person("Carol", 35)
);

// Sort by age
people.sort(Comparator.comparingInt(Person::getAge));

// Sort by name, then age
people.sort(Comparator.comparing(Person::getName)
                      .thenComparingInt(Person::getAge));
```

### Filtering with Predicates

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Filter even numbers
Predicate<Integer> isEven = num -> num % 2 == 0;
List<Integer> evenNumbers = numbers.stream()
                                   .filter(isEven)
                                   .collect(Collectors.toList());

// Combining predicates
Predicate<Integer> isGreaterThan5 = num -> num > 5;
Predicate<Integer> combined = isEven.and(isGreaterThan5);

List<Integer> result = numbers.stream()
                              .filter(combined)
                              .collect(Collectors.toList());
// [6, 8, 10]

// Or
Predicate<Integer> orCombined = isEven.or(isGreaterThan5);

// Negate
Predicate<Integer> isOdd = isEven.negate();
```

### Transformation with Functions

```java
List<String> words = Arrays.asList("hello", "world", "java");

// Transform to uppercase
Function<String, String> toUpper = String::toUpperCase;
List<String> upperWords = words.stream()
                               .map(toUpper)
                               .collect(Collectors.toList());

// Chain functions
Function<String, String> addExclamation = s -> s + "!";
Function<String, String> combined = toUpper.andThen(addExclamation);

List<String> result = words.stream()
                           .map(combined)
                           .collect(Collectors.toList());
// ["HELLO!", "WORLD!", "JAVA!"]

// Compose
Function<String, Integer> length = String::length;
Function<Integer, Integer> doubled = x -> x * 2;
Function<String, Integer> doubleLength = length.andThen(doubled);

System.out.println(doubleLength.apply("hello"));  // 10
```

---

# Streams API

## What is a Stream?

A stream is a sequence of elements that supports sequential and parallel aggregate operations. Streams don't store data; they operate on the source data.

**Stream Pipeline:**
```
Source → Intermediate Operations → Terminal Operation
```

### Creating Streams

```java
import java.util.stream.*;
import java.util.Arrays;

public class StreamCreation {
    public static void main(String[] args) {
        // 1. From Collection
        List<String> list = Arrays.asList("A", "B", "C");
        Stream<String> stream1 = list.stream();
        
        // 2. From Array
        String[] array = {"A", "B", "C"};
        Stream<String> stream2 = Arrays.stream(array);
        
        // 3. Stream.of()
        Stream<String> stream3 = Stream.of("A", "B", "C");
        
        // 4. Stream.builder()
        Stream<String> stream4 = Stream.<String>builder()
                                       .add("A")
                                       .add("B")
                                       .add("C")
                                       .build();
        
        // 5. Stream.generate() - infinite stream
        Stream<Double> randomNumbers = Stream.generate(Math::random);
        
        // 6. Stream.iterate() - infinite stream
        Stream<Integer> evenNumbers = Stream.iterate(0, n -> n + 2);
        
        // 7. IntStream, LongStream, DoubleStream
        IntStream intStream = IntStream.range(1, 5);  // 1,2,3,4
        IntStream intStream2 = IntStream.rangeClosed(1, 5);  // 1,2,3,4,5
        
        // 8. From String
        IntStream chars = "hello".chars();
        
        // 9. Parallel stream
        Stream<String> parallelStream = list.parallelStream();
    }
}
```

## Intermediate Operations

**Characteristics:**
- Return a new stream
- Lazy (not executed until terminal operation)
- Can be chained

### filter()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Filter even numbers
List<Integer> evenNumbers = numbers.stream()
                                   .filter(n -> n % 2 == 0)
                                   .collect(Collectors.toList());
// [2, 4, 6, 8, 10]

// Multiple filters
List<Integer> result = numbers.stream()
                              .filter(n -> n > 3)
                              .filter(n -> n % 2 == 0)
                              .collect(Collectors.toList());
// [4, 6, 8, 10]
```

### map()

```java
List<String> words = Arrays.asList("hello", "world", "java");

// Transform to uppercase
List<String> upperWords = words.stream()
                               .map(String::toUpperCase)
                               .collect(Collectors.toList());
// [HELLO, WORLD, JAVA]

// Transform to lengths
List<Integer> lengths = words.stream()
                             .map(String::length)
                             .collect(Collectors.toList());
// [5, 5, 4]

// Transform objects
List<Person> people = Arrays.asList(
    new Person("Alice", 30),
    new Person("Bob", 25)
);

List<String> names = people.stream()
                           .map(Person::getName)
                           .collect(Collectors.toList());
```

### flatMap()

```java
// Flatten nested collections
List<List<Integer>> nested = Arrays.asList(
    Arrays.asList(1, 2, 3),
    Arrays.asList(4, 5),
    Arrays.asList(6, 7, 8, 9)
);

List<Integer> flattened = nested.stream()
                                 .flatMap(List::stream)
                                 .collect(Collectors.toList());
// [1, 2, 3, 4, 5, 6, 7, 8, 9]

// Split and flatten strings
List<String> sentences = Arrays.asList("Hello World", "Java Streams");

List<String> words = sentences.stream()
                              .flatMap(s -> Arrays.stream(s.split(" ")))
                              .collect(Collectors.toList());
// [Hello, World, Java, Streams]

// flatten Optional
List<Optional<String>> optionals = Arrays.asList(
    Optional.of("A"),
    Optional.empty(),
    Optional.of("B")
);

List<String> values = optionals.stream()
                               .flatMap(Optional::stream)
                               .collect(Collectors.toList());
// [A, B]
```

### distinct()

```java
List<Integer> numbers = Arrays.asList(1, 2, 2, 3, 3, 3, 4, 5);

List<Integer> unique = numbers.stream()
                              .distinct()
                              .collect(Collectors.toList());
// [1, 2, 3, 4, 5]
```

### sorted()

```java
List<Integer> numbers = Arrays.asList(5, 2, 8, 1, 9);

// Natural order
List<Integer> sorted = numbers.stream()
                              .sorted()
                              .collect(Collectors.toList());
// [1, 2, 5, 8, 9]

// Reverse order
List<Integer> reversed = numbers.stream()
                                .sorted(Comparator.reverseOrder())
                                .collect(Collectors.toList());
// [9, 8, 5, 2, 1]

// Sort objects
List<Person> people = Arrays.asList(
    new Person("Charlie", 35),
    new Person("Alice", 30),
    new Person("Bob", 25)
);

List<Person> sortedPeople = people.stream()
                                  .sorted(Comparator.comparing(Person::getName))
                                  .collect(Collectors.toList());

// Sort by age, then name
List<Person> sorted2 = people.stream()
                             .sorted(Comparator.comparing(Person::getAge)
                                               .thenComparing(Person::getName))
                             .collect(Collectors.toList());
```

### limit() and skip()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Take first 5
List<Integer> first5 = numbers.stream()
                              .limit(5)
                              .collect(Collectors.toList());
// [1, 2, 3, 4, 5]

// Skip first 5
List<Integer> after5 = numbers.stream()
                              .skip(5)
                              .collect(Collectors.toList());
// [6, 7, 8, 9, 10]

// Pagination: skip 10, take 5
List<Integer> page = numbers.stream()
                            .skip(10)
                            .limit(5)
                            .collect(Collectors.toList());
```

### peek()

```java
// For debugging - intermediate operation that performs action
List<Integer> result = numbers.stream()
                              .peek(n -> System.out.println("Original: " + n))
                              .filter(n -> n % 2 == 0)
                              .peek(n -> System.out.println("After filter: " + n))
                              .map(n -> n * 2)
                              .peek(n -> System.out.println("After map: " + n))
                              .collect(Collectors.toList());
```

## Terminal Operations

**Characteristics:**
- Trigger stream processing
- Produce a result or side-effect
- Stream cannot be reused after terminal operation

### forEach()

```java
List<String> names = Arrays.asList("Alice", "Bob", "Carol");

// Iterate and print
names.stream()
     .forEach(System.out::println);

// Order guaranteed with forEachOrdered (even in parallel streams)
names.parallelStream()
     .forEachOrdered(System.out::println);
```

### collect()

```java
List<String> names = Arrays.asList("Alice", "Bob", "Carol", "David");

// Collect to List
List<String> list = names.stream()
                         .filter(n -> n.length() > 3)
                         .collect(Collectors.toList());

// Collect to Set
Set<String> set = names.stream()
                       .collect(Collectors.toSet());

// Collect to Map
List<Person> people = Arrays.asList(
    new Person("Alice", 30),
    new Person("Bob", 25)
);

Map<String, Integer> nameToAge = people.stream()
    .collect(Collectors.toMap(Person::getName, Person::getAge));

// Joining strings
String joined = names.stream()
                     .collect(Collectors.joining());  // "AliceBobCarolDavid"

String withDelimiter = names.stream()
                            .collect(Collectors.joining(", "));  // "Alice, Bob, Carol, David"

String withPrefixSuffix = names.stream()
                               .collect(Collectors.joining(", ", "[", "]"));  // "[Alice, Bob, Carol, David]"

// Grouping
Map<Integer, List<Person>> byAge = people.stream()
    .collect(Collectors.groupingBy(Person::getAge));

// Partitioning (special case of grouping - boolean key)
Map<Boolean, List<Person>> adults = people.stream()
    .collect(Collectors.partitioningBy(p -> p.getAge() >= 18));

// Counting
Map<Integer, Long> ageCount = people.stream()
    .collect(Collectors.groupingBy(Person::getAge, Collectors.counting()));

// Summing
int totalAge = people.stream()
                     .collect(Collectors.summingInt(Person::getAge));

// Averaging
double avgAge = people.stream()
                      .collect(Collectors.averagingInt(Person::getAge));

// Summary statistics
IntSummaryStatistics stats = people.stream()
    .collect(Collectors.summarizingInt(Person::getAge));
System.out.println("Max: " + stats.getMax());
System.out.println("Min: " + stats.getMin());
System.out.println("Average: " + stats.getAverage());
```

### reduce()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Sum
int sum = numbers.stream()
                 .reduce(0, (a, b) -> a + b);  // 15

int sum2 = numbers.stream()
                  .reduce(0, Integer::sum);  // 15

// Product
int product = numbers.stream()
                     .reduce(1, (a, b) -> a * b);  // 120

// Max
Optional<Integer> max = numbers.stream()
                               .reduce((a, b) -> a > b ? a : b);

Optional<Integer> max2 = numbers.stream()
                                .reduce(Integer::max);

// Min
Optional<Integer> min = numbers.stream()
                               .reduce(Integer::min);

// String concatenation
List<String> words = Arrays.asList("Hello", "World", "Java");
String concatenated = words.stream()
                           .reduce("", (a, b) -> a + " " + b);  // " Hello World Java"
```

### count()

```java
long count = numbers.stream()
                    .filter(n -> n % 2 == 0)
                    .count();
```

### anyMatch(), allMatch(), noneMatch()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Check if any element matches
boolean hasEven = numbers.stream()
                         .anyMatch(n -> n % 2 == 0);  // true

// Check if all elements match
boolean allPositive = numbers.stream()
                             .allMatch(n -> n > 0);  // true

// Check if no elements match
boolean noNegative = numbers.stream()
                            .noneMatch(n -> n < 0);  // true
```

### findFirst(), findAny()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Find first element
Optional<Integer> first = numbers.stream()
                                 .filter(n -> n > 3)
                                 .findFirst();  // Optional[4]

// Find any element (useful in parallel streams)
Optional<Integer> any = numbers.stream()
                               .filter(n -> n > 3)
                               .findAny();  // Optional[4] or Optional[5]
```

### min(), max()

```java
List<Integer> numbers = Arrays.asList(5, 2, 8, 1, 9);

Optional<Integer> min = numbers.stream()
                               .min(Integer::compareTo);  // Optional[1]

Optional<Integer> max = numbers.stream()
                               .max(Integer::compareTo);  // Optional[9]

// For objects
Optional<Person> youngest = people.stream()
                                  .min(Comparator.comparing(Person::getAge));
```

## Specialized Streams

### IntStream, LongStream, DoubleStream

```java
// Avoid boxing/unboxing overhead

// IntStream
IntStream intStream = IntStream.range(1, 5);  // 1,2,3,4
IntStream intStream2 = IntStream.rangeClosed(1, 5);  // 1,2,3,4,5

int sum = IntStream.range(1, 101).sum();  // 5050

double average = IntStream.range(1, 11).average().orElse(0);  // 5.5

int max = IntStream.of(5, 2, 8, 1, 9).max().orElse(0);  // 9

// Convert to boxed Stream
Stream<Integer> boxed = IntStream.range(1, 5).boxed();

// mapToInt, mapToLong, mapToDouble
List<String> numbers = Arrays.asList("1", "2", "3");
int sum2 = numbers.stream()
                  .mapToInt(Integer::parseInt)
                  .sum();

List<Person> people = Arrays.asList(
    new Person("Alice", 30),
    new Person("Bob", 25)
);

double avgAge = people.stream()
                      .mapToInt(Person::getAge)
                      .average()
                      .orElse(0);
```

## Parallel Streams

```java
List<Integer> numbers = IntStream.range(1, 1000000)
                                 .boxed()
                                 .collect(Collectors.toList());

// Sequential stream
long start = System.currentTimeMillis();
long count1 = numbers.stream()
                     .filter(n -> n % 2 == 0)
                     .count();
long sequential = System.currentTimeMillis() - start;

// Parallel stream
start = System.currentTimeMillis();
long count2 = numbers.parallelStream()
                     .filter(n -> n % 2 == 0)
                     .count();
long parallel = System.currentTimeMillis() - start;

System.out.println("Sequential: " + sequential + "ms");
System.out.println("Parallel: " + parallel + "ms");

// Convert between sequential and parallel
Stream<Integer> stream = numbers.stream();
Stream<Integer> parallelStream = stream.parallel();
Stream<Integer> sequentialStream = parallelStream.sequential();
```

**When to use Parallel Streams:**
- ✅ Large dataset
- ✅ Computationally expensive operations
- ✅ Independent operations (no shared state)
- ❌ Small datasets (overhead > benefit)
- ❌ I/O operations (not CPU-bound)
- ❌ Operations with side effects

## Practical Stream Examples

### Example 1: Filter and Transform

```java
List<Employee> employees = Arrays.asList(
    new Employee("Alice", 30, 50000),
    new Employee("Bob", 25, 40000),
    new Employee("Carol", 35, 60000),
    new Employee("David", 28, 45000)
);

// Get names of employees earning > 45000
List<String> highEarners = employees.stream()
    .filter(e -> e.getSalary() > 45000)
    .map(Employee::getName)
    .collect(Collectors.toList());
```

### Example 2: Group and Count

```java
List<String> words = Arrays.asList("apple", "banana", "apricot", "cherry", "blueberry");

// Group by first letter
Map<Character, List<String>> grouped = words.stream()
    .collect(Collectors.groupingBy(w -> w.charAt(0)));

// Count by first letter
Map<Character, Long> counts = words.stream()
    .collect(Collectors.groupingBy(w -> w.charAt(0), Collectors.counting()));
```

### Example 3: Finding Duplicates

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 2, 4, 5, 3, 6);

Set<Integer> seen = new HashSet<>();
Set<Integer> duplicates = numbers.stream()
    .filter(n -> !seen.add(n))
    .collect(Collectors.toSet());
```

### Example 4: Flatten and Process

```java
List<Order> orders = Arrays.asList(
    new Order(Arrays.asList(10.0, 20.0, 30.0)),
    new Order(Arrays.asList(15.0, 25.0)),
    new Order(Arrays.asList(5.0, 10.0, 15.0, 20.0))
);

// Get all item prices > 15
List<Double> prices = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .filter(price -> price > 15)
    .collect(Collectors.toList());

// Total revenue
double total = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .reduce(0.0, Double::sum);
```

---

# Multithreading & Concurrency

## Process vs Thread

```
┌─────────────────────────────────────────┐
│  PROCESS                                │
│  ┌───────────────────────────────────┐  │
│  │  Heap Memory                      │  │
│  │  (Shared by all threads)          │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌────────────┐  ┌────────────┐         │
│  │  Thread 1  │  │  Thread 2  │         │
│  ├────────────┤  ├────────────┤         │
│  │  Stack     │  │  Stack     │         │
│  │  Registers │  │  Registers │         │
│  │  PC        │  │  PC        │         │
│  └────────────┘  └────────────┘         │
└─────────────────────────────────────────┘
```

**Process:** Independent execution environment with its own memory space  
**Thread:** Lightweight process, shares memory within the same process

## Creating Threads

### Method 1: Extend Thread Class

```java
public class MyThread extends Thread {
    @Override
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println(Thread.currentThread().getName() + ": " + i);
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

// Usage
MyThread thread1 = new MyThread();
MyThread thread2 = new MyThread();
thread1.start();  // Don't call run() directly!
thread2.start();
```

### Method 2: Implement Runnable Interface

```java
public class MyRunnable implements Runnable {
    @Override
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println(Thread.currentThread().getName() + ": " + i);
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

// Usage
Thread thread1 = new Thread(new MyRunnable());
Thread thread2 = new Thread(new MyRunnable());
thread1.start();
thread2.start();

// Lambda
Thread thread3 = new Thread(() -> {
    System.out.println("Running in: " + Thread.currentThread().getName());
});
thread3.start();
```

### Method 3: Callable and Future

```java
import java.util.concurrent.*;

public class MyCallable implements Callable<Integer> {
    @Override
    public Integer call() throws Exception {
        int sum = 0;
        for (int i = 1; i <= 100; i++) {
            sum += i;
        }
        return sum;
    }
}

// Usage
ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(new MyCallable());

try {
    Integer result = future.get();  // Blocking call
    System.out.println("Result: " + result);
} catch (InterruptedException | ExecutionException e) {
    e.printStackTrace();
} finally {
    executor.shutdown();
}
```

## Thread Lifecycle

```
┌───────────┐
│    NEW    │  thread.start()
└─────┬─────┘
      ↓
┌───────────┐
│ RUNNABLE  │ ←──────────┐
└─────┬─────┘            │
      ↓                  │
┌───────────┐            │
│  RUNNING  │            │
└─────┬─────┘            │
      ↓                  │
┌───────────┐  Wait/Sleep│
│  WAITING  │───────────→│
│  BLOCKED  │  Notify    │
│  TIMED_   │  Lock      │
│  WAITING  │  Timeout   │
└───────────┘            │
      ↓                  │
┌───────────┐            │
│TERMINATED │            │
└───────────┘            │
```

## Thread Methods

```java
Thread thread = new Thread(() -> {
    System.out.println("Thread running");
});

// Start thread
thread.start();

// Get thread name
String name = thread.getName();

// Set thread name
thread.setName("MyThread");

// Get thread ID
long id = thread.getId();

// Get thread priority (1-10)
int priority = thread.getPriority();

// Set thread priority
thread.setPriority(Thread.MAX_PRIORITY);  // 10
thread.setPriority(Thread.MIN_PRIORITY);  // 1
thread.setPriority(Thread.NORM_PRIORITY); // 5

// Check if alive
boolean isAlive = thread.isAlive();

// Check if daemon
boolean isDaemon = thread.isDaemon();

// Set as daemon (must be before start())
thread.setDaemon(true);

// Join - wait for thread to complete
try {
    thread.join();  // Wait indefinitely
    thread.join(1000);  // Wait max 1 second
} catch (InterruptedException e) {
    e.printStackTrace();
}

// Sleep current thread
try {
    Thread.sleep(1000);  // 1 second
} catch (InterruptedException e) {
    e.printStackTrace();
}

// Yield - hint to scheduler
Thread.yield();

// Current thread
Thread current = Thread.currentThread();
```

## Synchronization

### Problem: Race Condition

```java
public class Counter {
    private int count = 0;
    
    public void increment() {
        count++;  // Not atomic! Read-Modify-Write
    }
    
    public int getCount() {
        return count;
    }
}

// Race condition - incorrect result
Counter counter = new Counter();

Thread t1 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        counter.increment();
    }
});

Thread t2 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        counter.increment();
    }
});

t1.start();
t2.start();
t1.join();
t2.join();

System.out.println(counter.getCount());  // Expected: 2000, Actual: < 2000
```

### Solution 1: Synchronized Method

```java
public class Counter {
    private int count = 0;
    
    public synchronized void increment() {
        count++;
    }
    
    public synchronized int getCount() {
        return count;
    }
}
```

### Solution 2: Synchronized Block

```java
public class Counter {
    private int count = 0;
    private Object lock = new Object();
    
    public void increment() {
        synchronized (lock) {
            count++;
        }
    }
    
    public int getCount() {
        synchronized (lock) {
            return count;
        }
    }
}

// Can synchronize on 'this'
public void increment() {
    synchronized (this) {
        count++;
    }
}
```

### Solution 3: Atomic Classes

```java
import java.util.concurrent.atomic.*;

public class Counter {
    private AtomicInteger count = new AtomicInteger(0);
    
    public void increment() {
        count.incrementAndGet();  // Atomic operation
    }
    
    public int getCount() {
        return count.get();
    }
}

// Other atomic operations
AtomicInteger num = new AtomicInteger(0);
num.set(10);
int value = num.get();
int prev = num.getAndSet(20);
num.compareAndSet(20, 30);  // CAS operation
num.addAndGet(5);
num.decrementAndGet();
```

## Inter-thread Communication

### wait(), notify(), notifyAll()

```java
public class ProducerConsumer {
    private Queue<Integer> queue = new LinkedList<>();
    private int capacity = 5;
    
    public synchronized void produce() throws InterruptedException {
        int value = 0;
        while (true) {
            while (queue.size() == capacity) {
                wait();  // Release lock and wait
            }
            
            System.out.println("Produced: " + value);
            queue.add(value++);
            
            notify();  // Wake up one waiting thread
            Thread.sleep(1000);
        }
    }
    
    public synchronized void consume() throws InterruptedException {
        while (true) {
            while (queue.isEmpty()) {
                wait();  // Release lock and wait
            }
            
            int value = queue.poll();
            System.out.println("Consumed: " + value);
            
            notify();  // Wake up one waiting thread
            Thread.sleep(1000);
        }
    }
}

// Usage
ProducerConsumer pc = new ProducerConsumer();

Thread producer = new Thread(() -> {
    try {
        pc.produce();
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});

Thread consumer = new Thread(() -> {
    try {
        pc.consume();
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});

producer.start();
consumer.start();
```

## Locks (java.util.concurrent.locks)

### ReentrantLock

```java
import java.util.concurrent.locks.*;

public class Counter {
    private int count = 0;
    private Lock lock = new ReentrantLock();
    
    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();  // Always unlock in finally
        }
    }
    
    // Try lock with timeout
    public void safeIncrement() {
        try {
            if (lock.tryLock(1, TimeUnit.SECONDS)) {
                try {
                    count++;
                } finally {
                    lock.unlock();
                }
            } else {
                System.out.println("Could not acquire lock");
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

### ReadWriteLock

```java
import java.util.concurrent.locks.*;

public class Cache {
    private Map<String, String> cache = new HashMap<>();
    private ReadWriteLock lock = new ReentrantReadWriteLock();
    
    public String get(String key) {
        lock.readLock().lock();  // Multiple readers allowed
        try {
            return cache.get(key);
        } finally {
            lock.readLock().unlock();
        }
    }
    
    public void put(String key, String value) {
        lock.writeLock().lock();  // Exclusive write access
        try {
            cache.put(key, value);
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

## Executor Framework

### ExecutorService

```java
import java.util.concurrent.*;

public class ExecutorDemo {
    public static void main(String[] args) {
        // 1. Single thread executor
        ExecutorService executor1 = Executors.newSingleThreadExecutor();
        
        // 2. Fixed thread pool
        ExecutorService executor2 = Executors.newFixedThreadPool(5);
        
        // 3. Cached thread pool (creates threads as needed)
        ExecutorService executor3 = Executors.newCachedThreadPool();
        
        // 4. Scheduled executor
        ScheduledExecutorService executor4 = Executors.newScheduledThreadPool(3);
        
        // Execute Runnable
        executor2.execute(() -> {
            System.out.println("Task executed by: " + Thread.currentThread().getName());
        });
        
        // Submit Callable
        Future<Integer> future = executor2.submit(() -> {
            return 42;
        });
        
        try {
            Integer result = future.get();  // Blocking
            System.out.println("Result: " + result);
        } catch (InterruptedException | ExecutionException e) {
            e.printStackTrace();
        }
        
        // Shutdown
        executor2.shutdown();  // No new tasks accepted
        
        try {
            if (!executor2.awaitTermination(60, TimeUnit.SECONDS)) {
                executor2.shutdownNow();  // Force shutdown
            }
        } catch (InterruptedException e) {
            executor2.shutdownNow();
        }
    }
}
```

### ScheduledExecutorService

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// Execute after delay
scheduler.schedule(() -> {
    System.out.println("Task executed after 5 seconds");
}, 5, TimeUnit.SECONDS);

// Execute periodically (fixed rate)
scheduler.scheduleAtFixedRate(() -> {
    System.out.println("Task executed every 2 seconds");
}, 0, 2, TimeUnit.SECONDS);  // initialDelay=0, period=2

// Execute periodically (fixed delay)
scheduler.scheduleWithFixedDelay(() -> {
    System.out.println("Task executed 2 seconds after previous completion");
}, 0, 2, TimeUnit.SECONDS);
```

### CompletableFuture (Java 8+)

```java
import java.util.concurrent.CompletableFuture;

// Asynchronous computation
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // Long running task
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
    return "Result";
});

// Chain operations
future.thenApply(result -> result.toUpperCase())
      .thenAccept(result -> System.out.println(result))
      .thenRun(() -> System.out.println("Done"));

// Combine futures
CompletableFuture<Integer> future1 = CompletableFuture.supplyAsync(() -> 10);
CompletableFuture<Integer> future2 = CompletableFuture.supplyAsync(() -> 20);

CompletableFuture<Integer> combined = future1.thenCombine(future2, (a, b) -> a + b);

// Handle exceptions
CompletableFuture<String> futureWithError = CompletableFuture.supplyAsync(() -> {
    if (true) throw new RuntimeException("Error!");
    return "Success";
}).exceptionally(ex -> {
    System.out.println("Exception: " + ex.getMessage());
    return "Default";
});

// Wait for all
CompletableFuture<Void> allOf = CompletableFuture.allOf(future1, future2);
allOf.join();

// Wait for any
CompletableFuture<Object> anyOf = CompletableFuture.anyOf(future1, future2);
```

## Concurrent Collections

```java
import java.util.concurrent.*;

// ConcurrentHashMap
Map<String, Integer> map = new ConcurrentHashMap<>();
map.put("key", 1);
map.putIfAbsent("key", 2);  // Atomic operation

// CopyOnWriteArrayList (good for read-heavy scenarios)
List<String> list = new CopyOnWriteArrayList<>();
list.add("item");

// BlockingQueue (producer-consumer)
BlockingQueue<String> queue = new ArrayBlockingQueue<>(10);
queue.put("item");  // Blocks if full
String item = queue.take();  // Blocks if empty

// ConcurrentLinkedQueue (non-blocking)
Queue<String> concurrentQueue = new ConcurrentLinkedQueue<>();
```

---

# Memory Management & Garbage Collection

## Java Memory Structure

```
┌────────────────────────────────────────┐
│  JVM MEMORY                            │
├────────────────────────────────────────┤
│                                        │
│  ┌─────────────────────────────────┐   │
│  │  HEAP (Shared)                  │   │
│  │  ┌───────────────────────────┐  │   │
│  │  │  Young Generation         │  │   │
│  │  │  - Eden Space             │  │   │
│  │  │  - Survivor Space 0 (S0)  │  │   │
│  │  │  - Survivor Space 1 (S1)  │  │   │
│  │  └───────────────────────────┘  │   │
│  │  ┌───────────────────────────┐  │   │
│  │  │  Old Generation (Tenured) │  │   │
│  │  └───────────────────────────┘  │   │
│  └─────────────────────────────────┘   │
│                                        │
│  ┌─────────────────────────────────┐   │
│  │  METASPACE (Java 8+)            │   │
│  │  - Class metadata               │   │
│  │  - Static variables             │   │
│  └─────────────────────────────────┘   │
│                                        │
│  ┌─────────────────────────────────┐   │
│  │  STACK (Per Thread)             │   │
│  │  - Local variables              │   │
│  │  - Method calls                 │   │
│  │  - References                   │   │
│  └─────────────────────────────────┘   │
│                                        │
│  ┌─────────────────────────────────┐   │
│  │  PC Register (Per Thread)       │   │
│  └─────────────────────────────────┘   │
│                                        │
│  ┌─────────────────────────────────┐   │
│  │  Native Method Stack            │   │
│  └─────────────────────────────────┘   │
└────────────────────────────────────────┘
```

### Stack vs Heap

**Stack:**
- Thread-specific
- Stores local variables and method calls
- LIFO (Last In First Out)
- Fast access
- Automatic memory management
- Limited size (StackOverflowError)

**Heap:**
- Shared across threads
- Stores objects and instance variables
- Slower access than stack
- Garbage collected
- Larger size (OutOfMemoryError)

```java
public void method() {
    int x = 10;           // Stack - primitive
    String str = "Hi";    // Stack - reference, Heap - "Hi" object
    Person p = new Person("Alice");  // Stack - reference, Heap - Person object
}
```

## Garbage Collection

### How GC Works

**Mark and Sweep Algorithm:**
1. **Mark:** Identify live objects (reachable from GC roots)
2. **Sweep:** Remove unmarked (dead) objects
3. **Compact:** Move live objects together (optional)

**GC Roots:**
- Local variables
- Active threads
- Static variables
- JNI references

### Object Lifecycle

```
┌──────────┐
│   NEW    │  Object created in Eden
└────┬─────┘
     ↓
┌──────────┐  Minor GC
│  ALIVE   │ ────────→ Survivor Space (S0/S1)
└────┬─────┘           Age++
     ↓
┌──────────┐  After multiple Minor GCs
│TENURED   │ ────────→ Old Generation
└────┬─────┘
     ↓
┌──────────┐  No references
│  DEAD    │ ────────→ Garbage Collected
└──────────┘
```

### Types of GC

```java
// 1. Minor GC - Young Generation
// Fast, frequent
// Collects Eden and Survivor spaces

// 2. Major GC / Full GC - Old Generation
// Slow, infrequent
// Collects entire heap

// 3. Mixed GC (G1 collector)
// Collects both young and old regions
```

### GC Algorithms

**1. Serial GC**
- Single thread
- Simple
- Good for small applications

**2. Parallel GC**
- Multiple threads
- Good throughput
- Default in Java 8

**3. CMS (Concurrent Mark Sweep)**
- Low pause time
- Concurrent marking
- Deprecated in Java 9

**4. G1 (Garbage First)**
- Region-based
- Predictable pause times
- Default in Java 9+

**5. ZGC**
- Ultra-low pause times
- Scalable
- Java 11+

**6. Shenandoah**
- Concurrent compacting
- Low pause times
- Java 12+

### Making Objects Eligible for GC

```java
public class GCDemo {
    public static void main(String[] args) {
        // 1. Nulling references
        Person p = new Person("Alice");
        p = null;  // Object eligible for GC
        
        // 2. Reassigning reference
        Person p1 = new Person("Bob");
        p1 = new Person("Carol");  // "Bob" object eligible for GC
        
        // 3. Object created inside method (local scope)
        createObject();  // Object eligible after method returns
        
        // 4. Island of Isolation
        Employee e1 = new Employee();
        Employee e2 = new Employee();
        e1.colleague = e2;
        e2.colleague = e1;
        e1 = null;
        e2 = null;  // Both objects eligible (circular reference doesn't prevent GC)
        
        // Request GC (not guaranteed to run immediately)
        System.gc();  // Or Runtime.getRuntime().gc();
    }
    
    public static void createObject() {
        Person temp = new Person("Temp");
        // temp eligible for GC after method returns
    }
}
```

### finalize() Method (Deprecated)

```java
public class Resource {
    @Override
    protected void finalize() throws Throwable {
        try {
            // Cleanup code
            System.out.println("Object garbage collected");
        } finally {
            super.finalize();
        }
    }
}

// Better alternative: try-with-resources
public class Resource implements AutoCloseable {
    @Override
    public void close() {
        // Cleanup code
        System.out.println("Resource closed");
    }
}

// Usage
try (Resource resource = new Resource()) {
    // Use resource
}  // Automatically closed
```

## Memory Leaks in Java

```java
// 1. Static field holding object reference
public class MemoryLeak {
    private static List<Object> list = new ArrayList<>();
    
    public void addObject(Object obj) {
        list.add(obj);  // Objects never removed - memory leak
    }
}

// 2. Unclosed resources
public void readFile() {
    FileInputStream fis = new FileInputStream("file.txt");
    // Forgot to close - memory leak
}

// Fix: Use try-with-resources
try (FileInputStream fis = new FileInputStream("file.txt")) {
    // Use file
}

// 3. Inner class holding outer class reference
public class Outer {
    private byte[] data = new byte[1000000];
    
    public Inner getInner() {
        return new Inner();
    }
    
    class Inner {
        // Implicitly holds reference to Outer
    }
}

// Fix: Use static inner class if outer reference not needed
static class Inner {
    // No implicit reference to Outer
}

// 4. ThreadLocal variables not removed
ThreadLocal<byte[]> threadLocal = new ThreadLocal<>();
threadLocal.set(new byte[1000000]);
// Forgot to remove - memory leak in thread pools
threadLocal.remove();  // Always remove when done
```

## Best Practices

```java
// 1. Use StringBuilder for string concatenation
// Bad
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i;  // Creates 1000 String objects
}

// Good
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);
}
String result = sb.toString();

// 2. Use primitives instead of wrappers when possible
// Bad
List<Integer> list = new ArrayList<>();  // Boxing overhead

// Good (when possible)
int[] array = new int[100];

// 3. Close resources
try (Connection conn = DriverManager.getConnection(url)) {
    // Use connection
}  // Automatically closed

// 4. Avoid unnecessary object creation
// Bad
String s = new String("hello");  // Creates 2 objects

// Good
String s = "hello";  // Uses string pool

// 5. Use object pools for expensive objects
// Example: Database connection pooling
```

---

# Java 8+ Modern Features

## Optional

```java
import java.util.Optional;

// Creating Optional
Optional<String> empty = Optional.empty();
Optional<String> nonEmpty = Optional.of("Hello");
Optional<String> nullable = Optional.ofNullable(null);  // May be null

// isPresent() and get()
if (nonEmpty.isPresent()) {
    String value = nonEmpty.get();
}

// ifPresent() - action if value present
nonEmpty.ifPresent(value -> System.out.println(value));

// orElse() - default value if empty
String value = nullable.orElse("Default");

// orElseGet() - lazy evaluation
String value2 = nullable.orElseGet(() -> computeDefault());

// orElseThrow() - throw exception if empty
String value3 = nullable.orElseThrow(() -> new IllegalStateException("No value"));

// map() - transform value
Optional<Integer> length = nonEmpty.map(String::length);

// flatMap() - for Optional-returning functions
Optional<String> upper = nonEmpty.flatMap(s -> Optional.of(s.toUpperCase()));

// filter() - conditionally keep value
Optional<String> filtered = nonEmpty.filter(s -> s.length() > 3);

// Practical example
public Optional<User> findUserById(Long id) {
    // May return null
    User user = database.getUserById(id);
    return Optional.ofNullable(user);
}

// Usage
Optional<User> userOpt = findUserById(123L);
userOpt.ifPresent(user -> System.out.println(user.getName()));

String userName = findUserById(123L)
    .map(User::getName)
    .orElse("Guest");
```

## LocalDate, LocalTime, LocalDateTime (Java 8+)

```java
import java.time.*;
import java.time.format.DateTimeFormatter;

// Current date/time
LocalDate today = LocalDate.now();
LocalTime currentTime = LocalTime.now();
LocalDateTime now = LocalDateTime.now();

// Specific date/time
LocalDate date = LocalDate.of(2024, 12, 25);
LocalDate date2 = LocalDate.of(2024, Month.DECEMBER, 25);
LocalTime time = LocalTime.of(14, 30, 0);
LocalDateTime dateTime = LocalDateTime.of(2024, 12, 25, 14, 30);

// Parsing
LocalDate parsed = LocalDate.parse("2024-12-25");
LocalDateTime parsedDT = LocalDateTime.parse("2024-12-25T14:30:00");

// Formatting
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String formatted = date.format(formatter);

// Arithmetic
LocalDate tomorrow = today.plusDays(1);
LocalDate nextWeek = today.plusWeeks(1);
LocalDate nextMonth = today.plusMonths(1);
LocalDate lastYear = today.minusYears(1);

// Comparison
boolean isBefore = date.isBefore(today);
boolean isAfter = date.isAfter(today);
boolean isEqual = date.isEqual(today);

// Getting components
int year = date.getYear();
Month month = date.getMonth();
int monthValue = date.getMonthValue();
int day = date.getDayOfMonth();
DayOfWeek dayOfWeek = date.getDayOfWeek();

// Period - date-based amount
Period period = Period.between(date, today);
int years = period.getYears();
int months = period.getMonths();
int days = period.getDays();

// Duration - time-based amount
Duration duration = Duration.between(time, currentTime);
long seconds = duration.getSeconds();

// Instant - timestamp
Instant instant = Instant.now();
long epochSecond = instant.getEpochSecond();

// ZonedDateTime - date-time with timezone
ZonedDateTime zdt = ZonedDateTime.now();
ZonedDateTime zdtNY = ZonedDateTime.now(ZoneId.of("America/New_York"));
```

## Interface Default and Static Methods

```java
public interface Vehicle {
    // Abstract method
    void start();
    
    // Default method (Java 8+)
    default void stop() {
        System.out.println("Vehicle stopped");
    }
    
    default void honk() {
        System.out.println("Beep beep!");
    }
    
    // Static method (Java 8+)
    static void service() {
        System.out.println("Vehicle serviced");
    }
}

public class Car implements Vehicle {
    @Override
    public void start() {
        System.out.println("Car started");
    }
    
    // Can override default method
    @Override
    public void stop() {
        System.out.println("Car stopped with brakes");
    }
}

// Usage
Car car = new Car();
car.start();  // "Car started"
car.stop();   // "Car stopped with brakes" (overridden)
car.honk();   // "Beep beep!" (default implementation)
Vehicle.service();  // "Vehicle serviced" (static method)
```

## Try-with-Resources Improvements (Java 9+)

```java
// Java 7-8: Must declare inside try
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    String line = reader.readLine();
}

// Java 9+: Can use effectively final variables
BufferedReader reader = new BufferedReader(new FileReader("file.txt"));
try (reader) {
    String line = reader.readLine();
}
```

## var (Local Variable Type Inference - Java 10+)

```java
// Type inferred from right-hand side
var message = "Hello";  // String
var number = 42;        // int
var list = new ArrayList<String>();  // ArrayList<String>
var map = new HashMap<String, Integer>();  // HashMap<String, Integer>

// In loops
for (var item : list) {
    System.out.println(item);
}

for (var entry : map.entrySet()) {
    var key = entry.getKey();
    var value = entry.getValue();
}

// Limitations
// var x;  ❌ Must be initialized
// var x = null;  ❌ Cannot infer from null
// var numbers = {1, 2, 3};  ❌ Cannot infer array type
```

## Text Blocks (Java 15+)

```java
// Traditional string
String html = "<html>\n" +
              "  <body>\n" +
              "    <h1>Hello</h1>\n" +
              "  </body>\n" +
              "</html>";

// Text block
String html2 = """
    <html>
      <body>
        <h1>Hello</h1>
      </body>
    </html>
    """;

// JSON example
String json = """
    {
      "name": "Alice",
      "age": 30,
      "city": "New York"
    }
    """;

// SQL example
String sql = """
    SELECT id, name, email
    FROM users
    WHERE age > 18
    ORDER BY name
    """;
```

## Record Classes (Java 14+)

```java
// Traditional class
public class Person {
    private final String name;
    private final int age;
    
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public String getName() { return name; }
    public int getAge() { return age; }
    
    @Override
    public boolean equals(Object o) { /* ... */ }
    
    @Override
    public int hashCode() { /* ... */ }
    
    @Override
    public String toString() { /* ... */ }
}

// Record (auto-generates constructor, getters, equals, hashCode, toString)
public record Person(String name, int age) {
    // Compact constructor for validation
    public Person {
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
    }
    
    // Can add instance methods
    public String greeting() {
        return "Hello, I'm " + name;
    }
    
    // Can add static methods
    public static Person of(String name) {
        return new Person(name, 0);
    }
}

// Usage
Person person = new Person("Alice", 30);
String name = person.name();  // Not getName()
int age = person.age();       // Not getAge()
System.out.println(person);   // Person[name=Alice, age=30]
```

## Sealed Classes (Java 17+)

```java
// Only specific classes can extend/implement
public sealed class Shape
    permits Circle, Rectangle, Triangle {
}

public final class Circle extends Shape {
    private double radius;
}

public final class Rectangle extends Shape {
    private double width;
    private double height;
}

public non-sealed class Triangle extends Shape {
    // Can be extended by any class
}

// Pattern matching with sealed classes
public double getArea(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius * c.radius;
        case Rectangle r -> r.width * r.height;
        case Triangle t -> /* calculate triangle area */;
        // No default needed - all cases covered
    };
}
```

## Pattern Matching (Java 16+)

```java
// instanceof with pattern matching
// Old way
if (obj instanceof String) {
    String str = (String) obj;
    System.out.println(str.length());
}

// New way (Java 16+)
if (obj instanceof String str) {
    System.out.println(str.length());
}

// In switch (Java 21 preview)
public String formatValue(Object obj) {
    return switch (obj) {
        case Integer i -> "int: " + i;
        case String s -> "String: " + s;
        case Long l -> "long: " + l;
        case null -> "null value";
        default -> "Unknown type";
    };
}

// With guards
public String classify(Object obj) {
    return switch (obj) {
        case String s when s.length() > 10 -> "Long string";
        case String s -> "Short string";
        case Integer i when i > 0 -> "Positive";
        case Integer i -> "Non-positive";
        default -> "Other";
    };
}
```

---

# Best Practices

## Naming Conventions

```java
// Classes - PascalCase
public class BankAccount { }

// Interfaces - PascalCase
public interface PaymentProcessor { }

// Methods - camelCase
public void calculateTotal() { }

// Variables - camelCase
int itemCount;
String userName;

// Constants - UPPER_SNAKE_CASE
public static final int MAX_SIZE = 100;
public static final String DEFAULT_NAME = "Unknown";

// Packages - lowercase
package com.company.project.module;

// Meaningful names
// Bad
int d;  // days?
String s;

// Good
int daysUntilExpiry;
String customerName;
```

## Code Organization

```java
public class Employee {
    // 1. Constants
    private static final int MAX_BONUS = 10000;
    
    // 2. Static variables
    private static int employeeCount = 0;
    
    // 3. Instance variables
    private String name;
    private int age;
    private double salary;
    
    // 4. Constructors
    public Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
        employeeCount++;
    }
    
    // 5. Static methods
    public static int getEmployeeCount() {
        return employeeCount;
    }
    
    // 6. Instance methods
    public void work() {
        System.out.println(name + " is working");
    }
    
    // 7. Getters/Setters
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
    
    // 8. equals, hashCode, toString
    @Override
    public boolean equals(Object o) { /* ... */ }
    
    @Override
    public int hashCode() { /* ... */ }
    
    @Override
    public String toString() { /* ... */ }
}
```

## SOLID Principles

### S - Single Responsibility Principle

```java
// Bad - multiple responsibilities
public class Employee {
    public void calculatePay() { }
    public void saveToDatabase() { }
    public void generateReport() { }
}

// Good - single responsibility
public class Employee {
    public void calculatePay() { }
}

public class EmployeeRepository {
    public void save(Employee employee) { }
}

public class EmployeeReportGenerator {
    public void generate(Employee employee) { }
}
```

### O - Open/Closed Principle

```java
// Bad - modification required for new types
public class AreaCalculator {
    public double calculate(Object shape) {
        if (shape instanceof Circle) {
            Circle circle = (Circle) shape;
            return Math.PI * circle.radius * circle.radius;
        } else if (shape instanceof Rectangle) {
            Rectangle rect = (Rectangle) shape;
            return rect.width * rect.height;
        }
        // Need to modify for new shapes
        return 0;
    }
}

// Good - open for extension, closed for modification
public interface Shape {
    double calculateArea();
}

public class Circle implements Shape {
    private double radius;
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

public class Rectangle implements Shape {
    private double width;
    private double height;
    
    @Override
    public double calculateArea() {
        return width * height;
    }
}

// No modification needed for new shapes
public class AreaCalculator {
    public double calculate(Shape shape) {
        return shape.calculateArea();
    }
}
```

### L - Liskov Substitution Principle

```java
// Bad - subclass changes behavior unexpectedly
public class Rectangle {
    protected int width;
    protected int height;
    
    public void setWidth(int width) {
        this.width = width;
    }
    
    public void setHeight(int height) {
        this.height = height;
    }
    
    public int getArea() {
        return width * height;
    }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(int width) {
        this.width = width;
        this.height = width;  // Violates LSP
    }
    
    @Override
    public void setHeight(int height) {
        this.width = height;
        this.height = height;  // Violates LSP
    }
}

// Good - separate hierarchies
public interface Shape {
    int getArea();
}

public class Rectangle implements Shape {
    private int width;
    private int height;
    
    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public int getArea() {
        return width * height;
    }
}

public class Square implements Shape {
    private int side;
    
    public Square(int side) {
        this.side = side;
    }
    
    @Override
    public int getArea() {
        return side * side;
    }
}
```

### I - Interface Segregation Principle

```java
// Bad - fat interface
public interface Worker {
    void work();
    void eat();
    void sleep();
}

// Robot doesn't eat or sleep
public class Robot implements Worker {
    @Override
    public void work() { /* work */ }
    
    @Override
    public void eat() { }  // Empty implementation
    
    @Override
    public void sleep() { }  // Empty implementation
}

// Good - segregated interfaces
public interface Workable {
    void work();
}

public interface Eatable {
    void eat();
}

public interface Sleepable {
    void sleep();
}

public class Human implements Workable, Eatable, Sleepable {
    @Override
    public void work() { /* work */ }
    
    @Override
    public void eat() { /* eat */ }
    
    @Override
    public void sleep() { /* sleep */ }
}

public class Robot implements Workable {
    @Override
    public void work() { /* work */ }
}
```

### D - Dependency Inversion Principle

```java
// Bad - high-level depends on low-level
public class MySQLDatabase {
    public void save(String data) { /* save to MySQL */ }
}

public class UserService {
    private MySQLDatabase database = new MySQLDatabase();  // Tight coupling
    
    public void saveUser(User user) {
        database.save(user.toString());
    }
}

// Good - depend on abstraction
public interface Database {
    void save(String data);
}

public class MySQLDatabase implements Database {
    @Override
    public void save(String data) { /* save to MySQL */ }
}

public class PostgreSQLDatabase implements Database {
    @Override
    public void save(String data) { /* save to PostgreSQL */ }
}

public class UserService {
    private Database database;  // Depend on abstraction
    
    public UserService(Database database) {
        this.database = database;
    }
    
    public void saveUser(User user) {
        database.save(user.toString());
    }
}

// Usage - dependency injection
Database db = new MySQLDatabase();
UserService service = new UserService(db);
```

## Common Best Practices

```java
// 1. Use StringBuilder for string concatenation in loops
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 100; i++) {
    sb.append(i);
}

// 2. Close resources properly
try (FileInputStream fis = new FileInputStream("file.txt")) {
    // Use resource
}

// 3. Override equals() and hashCode() together
@Override
public boolean equals(Object o) { /* ... */ }

@Override
public int hashCode() { /* ... */ }

// 4. Use @Override annotation
@Override
public String toString() { /* ... */ }

// 5. Fail fast with validation
public void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age cannot be negative");
    }
    this.age = age;
}

// 6. Use collections framework over arrays
List<String> list = new ArrayList<>();  // Flexible
String[] array = new String[10];        // Fixed size

// 7. Prefer interfaces over implementations
List<String> list = new ArrayList<>();  // Good
ArrayList<String> list = new ArrayList<>();  // Less flexible

// 8. Use enums instead of constants
// Bad
public static final int MONDAY = 1;
public static final int TUESDAY = 2;

// Good
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

// 9. Make fields private
private String name;  // Encapsulation

// 10. Use meaningful exception messages
throw new IllegalArgumentException("Age must be between 0 and 150, got: " + age);
```

---

## Summary

This guide covered:
- ✅ Java Fundamentals & JVM Architecture
- ✅ Object-Oriented Programming (Encapsulation, Inheritance, Polymorphism, Abstraction)
- ✅ Data Types, Variables & Control Flow
- ✅ Methods, Constructors & Exception Handling
- ✅ Collections Framework (List, Set, Map, Queue)
- ✅ Generics & Wildcards
- ✅ Lambda Expressions & Functional Interfaces
- ✅ Streams API for data processing
- ✅ Multithreading & Concurrency
- ✅ Memory Management & Garbage Collection
- ✅ Java 8+ Modern Features (Optional, LocalDate, Records, Sealed Classes)
- ✅ SOLID Principles & Best Practices

---

**Next Steps:**
- Practice with coding exercises
- Build projects using these concepts
- Explore advanced topics (Reactive Programming, Microservices)
- Learn frameworks (Spring, Hibernate)

**Resources:**
- Official Java Documentation: https://docs.oracle.com/javase/
- Java Tutorials: https://docs.oracle.com/javase/tutorial/
- Effective Java by Joshua Bloch
- Java Concurrency in Practice
