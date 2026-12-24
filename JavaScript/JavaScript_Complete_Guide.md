# JavaScript Complete Guide
## Quick Revision - Core Concepts, ES6+, Async & DOM

---

## Table of Contents
1. [Fundamentals](#fundamentals)
2. [Data Types & Variables](#data-types--variables)
3. [Functions](#functions)
4. [Objects & Prototypes](#objects--prototypes)
5. [Arrays & Methods](#arrays--methods)
6. [Asynchronous JavaScript](#asynchronous-javascript)
7. [ES6+ Features](#es6-features)
8. [DOM Manipulation](#dom-manipulation)
9. [Event Handling](#event-handling)
10. [Common Patterns](#common-patterns)

---

# Fundamentals

## JavaScript Execution

```
┌─────────────────────────────────────┐
│  JAVASCRIPT ENGINE                  │
├─────────────────────────────────────┤
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Call Stack                   │ │
│  │  - Executes code line by line │ │
│  │  - LIFO (Last In First Out)   │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Memory Heap                  │ │
│  │  - Stores objects & variables │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Web APIs                     │ │
│  │  - setTimeout, fetch, DOM     │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Callback Queue               │ │
│  │  - Waits for call stack       │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Event Loop                   │ │
│  │  - Monitors stack & queue     │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘
```

## Variables: var vs let vs const

```javascript
// var - function scoped, hoisted, can redeclare
var x = 1;
var x = 2;  // ✅ OK
console.log(x);  // 2

// let - block scoped, not hoisted, cannot redeclare
let y = 1;
// let y = 2;  // ❌ Error
y = 2;  // ✅ OK (reassignment)

// const - block scoped, not hoisted, cannot reassign
const z = 1;
// z = 2;  // ❌ Error
const obj = { name: 'Alice' };
obj.name = 'Bob';  // ✅ OK (mutating object)
```

**Scope Visualization:**
```javascript
function example() {
    var a = 1;      // Function scoped
    let b = 2;      // Block scoped
    const c = 3;    // Block scoped
    
    if (true) {
        var a = 10;     // ✅ Same variable (overwrites)
        let b = 20;     // ✅ New variable (block scoped)
        const c = 30;   // ✅ New variable (block scoped)
        console.log(a, b, c);  // 10, 20, 30
    }
    
    console.log(a, b, c);  // 10, 2, 3
}
```

## Hoisting

```javascript
// Variable hoisting
console.log(x);  // undefined (hoisted but not initialized)
var x = 5;

// console.log(y);  // ❌ ReferenceError
let y = 10;

// Function hoisting
greet();  // ✅ "Hello" (function declaration hoisted)
function greet() {
    console.log("Hello");
}

// sayHi();  // ❌ TypeError (variable hoisted, not function)
var sayHi = function() {
    console.log("Hi");
};
```

---

# Data Types & Variables

## Primitive Types

```javascript
// 7 Primitive Types
let str = "Hello";           // String
let num = 42;                // Number
let bool = true;             // Boolean
let undef = undefined;       // Undefined
let nul = null;              // Null
let sym = Symbol('id');      // Symbol (ES6)
let bigInt = 123n;           // BigInt (ES2020)

// Type checking
typeof str;      // "string"
typeof num;      // "number"
typeof bool;     // "boolean"
typeof undef;    // "undefined"
typeof nul;      // "object" (bug in JS)
typeof sym;      // "symbol"
typeof bigInt;   // "bigint"
```

## Type Coercion

```javascript
// Implicit coercion
"5" + 3;        // "53" (string concatenation)
"5" - 3;        // 2 (number subtraction)
"5" * "2";      // 10 (number multiplication)
true + 1;       // 2
false + 1;      // 1

// Explicit coercion
String(123);    // "123"
Number("123");  // 123
Boolean(1);     // true

// Truthy & Falsy
// Falsy: false, 0, "", null, undefined, NaN
// Everything else is truthy

if ("") console.log("Truthy");        // Not printed
if ("Hello") console.log("Truthy");   // ✅ Printed
if (0) console.log("Truthy");         // Not printed
if ([]) console.log("Truthy");        // ✅ Printed (empty array is truthy!)
```

## == vs ===

```javascript
// == (loose equality - with type coercion)
5 == "5";       // true
true == 1;      // true
null == undefined;  // true

// === (strict equality - no type coercion)
5 === "5";      // false
true === 1;     // false
null === undefined;  // false

// Always prefer === unless you specifically need coercion
```

---

# Functions

## Function Types

```javascript
// 1. Function Declaration
function add(a, b) {
    return a + b;
}

// 2. Function Expression
const subtract = function(a, b) {
    return a - b;
};

// 3. Arrow Function (ES6)
const multiply = (a, b) => a * b;

// 4. Arrow Function with block
const divide = (a, b) => {
    if (b === 0) return "Cannot divide by zero";
    return a / b;
};

// 5. IIFE (Immediately Invoked Function Expression)
(function() {
    console.log("Executed immediately");
})();
```

## Arrow Functions vs Regular Functions

```javascript
// 'this' binding difference

const obj = {
    name: "Alice",
    
    // Regular function - 'this' refers to obj
    regularFunc: function() {
        console.log(this.name);  // "Alice"
    },
    
    // Arrow function - 'this' refers to parent scope
    arrowFunc: () => {
        console.log(this.name);  // undefined (this = window/global)
    },
    
    // Practical use case
    delayedGreet: function() {
        setTimeout(() => {
            console.log(this.name);  // "Alice" (arrow captures parent 'this')
        }, 1000);
    }
};
```

## Default Parameters & Rest

```javascript
// Default parameters
function greet(name = "Guest", age = 18) {
    console.log(`Hello ${name}, age ${age}`);
}
greet();                    // "Hello Guest, age 18"
greet("Alice");             // "Hello Alice, age 18"
greet("Bob", 25);           // "Hello Bob, age 25"

// Rest parameters
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}
sum(1, 2, 3, 4, 5);  // 15
```

## Closures

```javascript
// Closure: Inner function has access to outer function's variables

function outer(x) {
    return function inner(y) {
        return x + y;  // 'inner' has access to 'x'
    };
}

const addFive = outer(5);
console.log(addFive(3));  // 8
console.log(addFive(10)); // 15

// Practical example: Private variables
function createCounter() {
    let count = 0;  // Private variable
    
    return {
        increment: () => ++count,
        decrement: () => --count,
        getCount: () => count
    };
}

const counter = createCounter();
console.log(counter.increment());  // 1
console.log(counter.increment());  // 2
console.log(counter.getCount());   // 2
// console.log(counter.count);     // undefined (private)
```

## Higher-Order Functions

```javascript
// Functions that take/return functions

// 1. Function taking function
function repeat(n, action) {
    for (let i = 0; i < n; i++) {
        action(i);
    }
}
repeat(3, console.log);  // 0, 1, 2

// 2. Function returning function
function multiplier(factor) {
    return num => num * factor;
}
const double = multiplier(2);
const triple = multiplier(3);
console.log(double(5));  // 10
console.log(triple(5));  // 15
```

---

# Objects & Prototypes

## Object Creation

```javascript
// 1. Object literal
const person1 = {
    name: "Alice",
    age: 30,
    greet() {
        console.log(`Hi, I'm ${this.name}`);
    }
};

// 2. Constructor function
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        console.log(`Hi, I'm ${this.name}`);
    };
}
const person2 = new Person("Bob", 25);

// 3. Object.create
const personProto = {
    greet() {
        console.log(`Hi, I'm ${this.name}`);
    }
};
const person3 = Object.create(personProto);
person3.name = "Carol";

// 4. Class (ES6)
class PersonClass {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    greet() {
        console.log(`Hi, I'm ${this.name}`);
    }
}
const person4 = new PersonClass("David", 35);
```

## Prototype Chain

```
┌─────────────────────────────────┐
│  person                         │
│  { name: "Alice", age: 30 }     │
└────────────┬────────────────────┘
             │ __proto__
             ↓
┌─────────────────────────────────┐
│  Person.prototype               │
│  { greet: function }            │
└────────────┬────────────────────┘
             │ __proto__
             ↓
┌─────────────────────────────────┐
│  Object.prototype               │
│  { toString, valueOf, etc }     │
└────────────┬────────────────────┘
             │ __proto__
             ↓
            null
```

```javascript
// Prototypal inheritance
function Animal(name) {
    this.name = name;
}
Animal.prototype.speak = function() {
    console.log(`${this.name} makes a sound`);
};

function Dog(name, breed) {
    Animal.call(this, name);  // Call parent constructor
    this.breed = breed;
}

// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
    console.log(`${this.name} barks!`);
};

const dog = new Dog("Buddy", "Golden Retriever");
dog.speak();  // "Buddy makes a sound"
dog.bark();   // "Buddy barks!"
```

## Object Methods

```javascript
const person = { name: "Alice", age: 30, city: "NYC" };

// Object.keys - returns array of keys
Object.keys(person);  // ["name", "age", "city"]

// Object.values - returns array of values
Object.values(person);  // ["Alice", 30, "NYC"]

// Object.entries - returns array of [key, value] pairs
Object.entries(person);  // [["name", "Alice"], ["age", 30], ["city", "NYC"]]

// Object.assign - copy/merge objects
const copy = Object.assign({}, person);
const merged = Object.assign({}, person, { job: "Developer" });

// Spread operator (better way)
const copy2 = { ...person };
const merged2 = { ...person, job: "Developer" };

// Destructuring
const { name, age } = person;
console.log(name, age);  // "Alice" 30
```

---

# Arrays & Methods

## Essential Array Methods

```javascript
const numbers = [1, 2, 3, 4, 5];

// map - transform each element
const doubled = numbers.map(n => n * 2);  // [2, 4, 6, 8, 10]

// filter - keep elements that pass test
const evens = numbers.filter(n => n % 2 === 0);  // [2, 4]

// reduce - reduce to single value
const sum = numbers.reduce((acc, n) => acc + n, 0);  // 15

// find - first element that passes test
const found = numbers.find(n => n > 3);  // 4

// some - at least one element passes test
const hasEven = numbers.some(n => n % 2 === 0);  // true

// every - all elements pass test
const allPositive = numbers.every(n => n > 0);  // true

// forEach - execute function for each element
numbers.forEach(n => console.log(n));

// sort - sorts array in place
const fruits = ["banana", "apple", "cherry"];
fruits.sort();  // ["apple", "banana", "cherry"]

const nums = [10, 5, 40, 25];
nums.sort((a, b) => a - b);  // [5, 10, 25, 40]
```

## Array Chaining

```javascript
const users = [
    { name: "Alice", age: 30, active: true },
    { name: "Bob", age: 25, active: false },
    { name: "Carol", age: 35, active: true },
    { name: "David", age: 28, active: true }
];

// Chain multiple operations
const result = users
    .filter(user => user.active)           // Active users only
    .map(user => user.name)                // Get names
    .sort()                                // Sort alphabetically
    .join(", ");                           // Join into string

console.log(result);  // "Alice, Carol, David"
```

## Spread & Destructuring

```javascript
// Array spread
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];  // [1, 2, 3, 4, 5, 6]

// Copy array
const copy = [...arr1];

// Array destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5];
console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5]

// Swap variables
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b);  // 2, 1
```

---

# Asynchronous JavaScript

## Callback Pattern

```javascript
// Callback hell (pyramid of doom)
setTimeout(() => {
    console.log("Step 1");
    setTimeout(() => {
        console.log("Step 2");
        setTimeout(() => {
            console.log("Step 3");
        }, 1000);
    }, 1000);
}, 1000);
```

## Promises

```javascript
// Creating a promise
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        const success = true;
        if (success) {
            resolve("Success!");
        } else {
            reject("Error!");
        }
    }, 1000);
});

// Consuming promise
promise
    .then(result => console.log(result))
    .catch(error => console.error(error))
    .finally(() => console.log("Done"));

// Chaining promises
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

**Promise States:**
```
┌──────────┐
│ PENDING  │  Initial state
└────┬─────┘
     │
     ├──→ ┌───────────┐
     │    │ FULFILLED │  Operation succeeded
     │    └───────────┘
     │
     └──→ ┌───────────┐
          │ REJECTED  │  Operation failed
          └───────────┘
```

## Async/Await

```javascript
// Async function returns a promise
async function fetchData() {
    try {
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error("Error:", error);
    }
}

// Sequential execution
async function sequential() {
    const result1 = await task1();  // Wait for task1
    const result2 = await task2();  // Then wait for task2
    return [result1, result2];
}

// Parallel execution
async function parallel() {
    const [result1, result2] = await Promise.all([
        task1(),  // Both run simultaneously
        task2()
    ]);
    return [result1, result2];
}
```

## Promise Methods

```javascript
// Promise.all - wait for all (fails if any fails)
Promise.all([promise1, promise2, promise3])
    .then(results => console.log(results))
    .catch(error => console.error(error));

// Promise.race - first to complete wins
Promise.race([promise1, promise2, promise3])
    .then(result => console.log(result));

// Promise.allSettled - wait for all (doesn't fail)
Promise.allSettled([promise1, promise2, promise3])
    .then(results => console.log(results));
// Results: [{ status: "fulfilled", value: ... }, { status: "rejected", reason: ... }]

// Promise.any - first to fulfill wins (ES2021)
Promise.any([promise1, promise2, promise3])
    .then(result => console.log(result));
```

---

# ES6+ Features

## Template Literals

```javascript
const name = "Alice";
const age = 30;

// Template literals
const greeting = `Hello, my name is ${name} and I'm ${age} years old.`;

// Multi-line strings
const html = `
    <div>
        <h1>${name}</h1>
        <p>Age: ${age}</p>
    </div>
`;

// Expression evaluation
const price = 100;
const message = `Total: $${price * 1.1}`;  // "Total: $110"
```

## Destructuring

```javascript
// Object destructuring
const user = { name: "Alice", age: 30, city: "NYC" };
const { name, age } = user;

// With different variable names
const { name: userName, age: userAge } = user;

// With default values
const { name, country = "USA" } = user;

// Nested destructuring
const employee = {
    name: "Bob",
    address: {
        city: "NYC",
        zip: "10001"
    }
};
const { address: { city, zip } } = employee;

// Array destructuring
const [a, b, c] = [1, 2, 3];
const [first, , third] = [1, 2, 3];  // Skip second
```

## Class Syntax

```javascript
class Person {
    // Constructor
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    // Instance method
    greet() {
        console.log(`Hi, I'm ${this.name}`);
    }
    
    // Static method
    static create(name, age) {
        return new Person(name, age);
    }
    
    // Getter
    get info() {
        return `${this.name}, ${this.age}`;
    }
    
    // Setter
    set age(value) {
        if (value < 0) throw new Error("Invalid age");
        this._age = value;
    }
}

// Inheritance
class Employee extends Person {
    constructor(name, age, job) {
        super(name, age);  // Call parent constructor
        this.job = job;
    }
    
    // Override method
    greet() {
        super.greet();  // Call parent method
        console.log(`I work as a ${this.job}`);
    }
}

const emp = new Employee("Alice", 30, "Developer");
emp.greet();
```

## Modules (ES6)

```javascript
// math.js - export
export const PI = 3.14159;
export function add(a, b) {
    return a + b;
}
export default function multiply(a, b) {
    return a * b;
}

// app.js - import
import multiply, { PI, add } from './math.js';
console.log(PI);           // 3.14159
console.log(add(2, 3));    // 5
console.log(multiply(2, 3)); // 6

// Import all
import * as Math from './math.js';
console.log(Math.PI);
console.log(Math.add(2, 3));
```

## Optional Chaining & Nullish Coalescing

```javascript
const user = {
    name: "Alice",
    address: {
        city: "NYC"
    }
};

// Optional chaining (?.)
const zip = user.address?.zip;  // undefined (no error)
const street = user.address?.street?.name;  // undefined

// Without optional chaining (old way)
const zip2 = user.address && user.address.zip;

// Nullish coalescing (??)
const port = process.env.PORT ?? 3000;  // 3000 if PORT is null/undefined

// Difference from ||
const value1 = 0 || 10;   // 10 (0 is falsy)
const value2 = 0 ?? 10;   // 0 (0 is not null/undefined)
```

---

# DOM Manipulation

## Selecting Elements

```javascript
// Get element by ID
const header = document.getElementById('header');

// Query selector (CSS selector)
const firstButton = document.querySelector('.btn');
const allButtons = document.querySelectorAll('.btn');

// Get elements by class/tag
const divs = document.getElementsByClassName('container');
const paragraphs = document.getElementsByTagName('p');
```

## Creating & Modifying Elements

```javascript
// Create element
const div = document.createElement('div');
div.className = 'container';
div.id = 'main';
div.textContent = 'Hello World';

// Set attributes
div.setAttribute('data-id', '123');
const dataId = div.getAttribute('data-id');

// Modify styles
div.style.color = 'blue';
div.style.backgroundColor = 'lightgray';

// Add classes
div.classList.add('active');
div.classList.remove('hidden');
div.classList.toggle('visible');
div.classList.contains('active');  // true

// Append to DOM
document.body.appendChild(div);

// Insert HTML
div.innerHTML = '<p>New paragraph</p>';
div.insertAdjacentHTML('beforeend', '<span>Text</span>');
```

## Traversing DOM

```javascript
const element = document.querySelector('.item');

// Parent
element.parentElement;
element.closest('.container');  // Find closest ancestor

// Children
element.children;           // HTMLCollection
element.firstElementChild;
element.lastElementChild;

// Siblings
element.nextElementSibling;
element.previousElementSibling;

// Remove element
element.remove();
```

---

# Event Handling

## Adding Event Listeners

```javascript
const button = document.querySelector('#btn');

// Method 1: addEventListener (preferred)
button.addEventListener('click', function(e) {
    console.log('Button clicked!');
    console.log(e.target);  // Element that triggered event
});

// Method 2: onclick property
button.onclick = function() {
    console.log('Clicked');
};

// Arrow function with event
button.addEventListener('click', (e) => {
    console.log(e.target.textContent);
});
```

## Event Object

```javascript
element.addEventListener('click', (event) => {
    event.preventDefault();     // Prevent default action
    event.stopPropagation();    // Stop event bubbling
    
    console.log(event.target);  // Element that triggered event
    console.log(event.type);    // Event type ("click")
    console.log(event.clientX); // Mouse X coordinate
    console.log(event.clientY); // Mouse Y coordinate
});
```

## Event Delegation

```javascript
// Instead of adding listener to each item
// Add one listener to parent (more efficient)

document.querySelector('#list').addEventListener('click', (e) => {
    if (e.target.matches('.item')) {
        console.log('Item clicked:', e.target.textContent);
    }
});

// Works even for dynamically added items!
```

## Common Events

```javascript
// Mouse events
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('mouseenter', handler);
element.addEventListener('mouseleave', handler);
element.addEventListener('mousemove', handler);

// Keyboard events
document.addEventListener('keydown', (e) => {
    console.log(e.key);        // Key name
    console.log(e.code);       // Physical key code
    console.log(e.ctrlKey);    // Ctrl pressed?
});

// Form events
input.addEventListener('focus', handler);
input.addEventListener('blur', handler);
input.addEventListener('input', handler);  // On value change
form.addEventListener('submit', (e) => {
    e.preventDefault();  // Prevent form submission
});

// Window events
window.addEventListener('load', handler);     // Page loaded
window.addEventListener('resize', handler);   // Window resized
window.addEventListener('scroll', handler);   // Page scrolled
```

---

# Common Patterns

## Debounce

```javascript
// Execute function only after delay since last call
function debounce(func, delay) {
    let timeout;
    return function(...args) {
        clearTimeout(timeout);
        timeout = setTimeout(() => func.apply(this, args), delay);
    };
}

// Usage: Search as user types
const searchInput = document.querySelector('#search');
const search = debounce((value) => {
    console.log('Searching for:', value);
}, 500);

searchInput.addEventListener('input', (e) => search(e.target.value));
```

## Throttle

```javascript
// Execute function at most once per interval
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

// Usage: Limit scroll event
window.addEventListener('scroll', throttle(() => {
    console.log('Scrolled!');
}, 1000));
```

## Module Pattern

```javascript
// Private variables and methods
const Calculator = (function() {
    // Private
    let result = 0;
    
    function log(msg) {
        console.log(msg);
    }
    
    // Public API
    return {
        add(n) {
            result += n;
            log(`Added ${n}, result: ${result}`);
            return this;
        },
        subtract(n) {
            result -= n;
            log(`Subtracted ${n}, result: ${result}`);
            return this;
        },
        getResult() {
            return result;
        }
    };
})();

Calculator.add(5).subtract(2);
console.log(Calculator.getResult());  // 3
```

## Observer Pattern

```javascript
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, listener) {
        if (!this.events[event]) {
            this.events[event] = [];
        }
        this.events[event].push(listener);
    }
    
    emit(event, ...args) {
        if (this.events[event]) {
            this.events[event].forEach(listener => listener(...args));
        }
    }
    
    off(event, listenerToRemove) {
        if (this.events[event]) {
            this.events[event] = this.events[event]
                .filter(listener => listener !== listenerToRemove);
        }
    }
}

// Usage
const emitter = new EventEmitter();
emitter.on('user:login', (user) => console.log(`${user} logged in`));
emitter.emit('user:login', 'Alice');
```

---

## Quick Reference

### Common Array Methods
```javascript
map()     // Transform
filter()  // Select
reduce()  // Combine
find()    // Find first
some()    // Check if any
every()   // Check if all
forEach() // Iterate
sort()    // Sort
slice()   // Copy portion
splice()  // Modify array
concat()  // Combine arrays
join()    // Array to string
```

### Common String Methods
```javascript
split()       // String to array
toLowerCase() // Convert case
toUpperCase()
trim()        // Remove whitespace
includes()    // Check substring
startsWith()
endsWith()
replace()     // Replace text
slice()       // Extract portion
substring()
indexOf()     // Find position
```

### Common Object Methods
```javascript
Object.keys()       // Get keys
Object.values()     // Get values
Object.entries()    // Get [key, value] pairs
Object.assign()     // Copy/merge
Object.freeze()     // Make immutable
Object.seal()       // Prevent additions
hasOwnProperty()    // Check property
```

---

**Key Concepts to Remember:**
- ✅ Use `const` by default, `let` when reassignment needed
- ✅ Prefer arrow functions for callbacks
- ✅ Use async/await over callbacks/promises for readability
- ✅ Understand `this` binding in different contexts
- ✅ Master array methods (map, filter, reduce)
- ✅ Use destructuring for cleaner code
- ✅ Event delegation for dynamic content
- ✅ Debounce expensive operations

**Modern JavaScript Checklist:**
- ES6+ syntax (arrow functions, classes, modules)
- Async patterns (Promises, async/await)
- Array & Object methods
- DOM manipulation & events
- Closures & scope
- Prototypal inheritance
