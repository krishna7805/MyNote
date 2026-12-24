# Stack in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Stack?](#what-is-a-stack)
2. [Implementation](#implementation)
3. [Common Operations](#common-operations)
4. [Common Problems](#common-problems)
5. [Applications](#applications)

---

# What is a Stack?

A **Stack** is a linear data structure that follows **LIFO** (Last In First Out) principle.

**Visual Representation:**
```
Stack Operations:

PUSH (Add)              POP (Remove)
   ↓                       ↑
┌─────┐               ┌─────┐
│  4  │ ← top         │  4  │ ← removed
├─────┤               ├─────┤
│  3  │               │  3  │ ← new top
├─────┤               ├─────┤
│  2  │               │  2  │
├─────┤               ├─────┤
│  1  │               │  1  │
└─────┘               └─────┘

Like a stack of plates:
- Add plate on top → PUSH
- Remove plate from top → POP
- Can only access top plate
```

**Key Operations:**
- **Push** - Add element to top - O(1)
- **Pop** - Remove element from top - O(1)
- **Peek/Top** - View top element - O(1)
- **isEmpty** - Check if empty - O(1)

---

# Implementation

## Using Array

```java
class Stack {
    private int[] arr;
    private int top;
    private int capacity;
    
    // Constructor
    public Stack(int size) {
        arr = new int[size];
        capacity = size;
        top = -1;
    }
    
    // Push element - O(1)
    public void push(int value) {
        if (isFull()) {
            System.out.println("Stack Overflow!");
            return;
        }
        arr[++top] = value;
    }
    
    // Pop element - O(1)
    public int pop() {
        if (isEmpty()) {
            System.out.println("Stack Underflow!");
            return -1;
        }
        return arr[top--];
    }
    
    // Peek top element - O(1)
    public int peek() {
        if (isEmpty()) {
            System.out.println("Stack is empty!");
            return -1;
        }
        return arr[top];
    }
    
    // Check if empty - O(1)
    public boolean isEmpty() {
        return top == -1;
    }
    
    // Check if full - O(1)
    public boolean isFull() {
        return top == capacity - 1;
    }
    
    // Get size - O(1)
    public int size() {
        return top + 1;
    }
    
    // Display stack - O(n)
    public void display() {
        if (isEmpty()) {
            System.out.println("Stack is empty");
            return;
        }
        System.out.print("Stack: ");
        for (int i = 0; i <= top; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Stack stack = new Stack(5);
        
        stack.push(10);
        stack.push(20);
        stack.push(30);
        
        stack.display();  // Stack: 10 20 30
        
        System.out.println("Top: " + stack.peek());  // 30
        System.out.println("Popped: " + stack.pop());  // 30
        
        stack.display();  // Stack: 10 20
    }
}
```

## Using Linked List

```java
class Node {
    int data;
    Node next;
    
    public Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class StackLL {
    private Node top;
    
    public StackLL() {
        this.top = null;
    }
    
    // Push - O(1)
    public void push(int value) {
        Node newNode = new Node(value);
        newNode.next = top;
        top = newNode;
    }
    
    // Pop - O(1)
    public int pop() {
        if (isEmpty()) {
            System.out.println("Stack is empty!");
            return -1;
        }
        int value = top.data;
        top = top.next;
        return value;
    }
    
    // Peek - O(1)
    public int peek() {
        if (isEmpty()) {
            System.out.println("Stack is empty!");
            return -1;
        }
        return top.data;
    }
    
    // Check if empty - O(1)
    public boolean isEmpty() {
        return top == null;
    }
}
```

## Using Java Collections

```java
import java.util.Stack;

Stack<Integer> stack = new Stack<>();

// Push elements
stack.push(10);
stack.push(20);
stack.push(30);

// Pop element
int top = stack.pop();  // 30

// Peek without removing
int peek = stack.peek();  // 20

// Check if empty
boolean empty = stack.isEmpty();

// Get size
int size = stack.size();

// Search element (1-based index from top)
int position = stack.search(10);
```

---

# Common Operations

## 1. Get Minimum in O(1)

```java
class MinStack {
    private Stack<Integer> stack;
    private Stack<Integer> minStack;
    
    public MinStack() {
        stack = new Stack<>();
        minStack = new Stack<>();
    }
    
    public void push(int value) {
        stack.push(value);
        
        if (minStack.isEmpty() || value <= minStack.peek()) {
            minStack.push(value);
        }
    }
    
    public int pop() {
        int value = stack.pop();
        
        if (value == minStack.peek()) {
            minStack.pop();
        }
        
        return value;
    }
    
    public int getMin() {
        return minStack.peek();
    }
}

// Example:
// Push: 5, 2, 8, 1
// getMin() returns 1 in O(1)
```

## 2. Reverse Stack

```java
public static void reverseStack(Stack<Integer> stack) {
    if (stack.isEmpty()) return;
    
    int temp = stack.pop();
    reverseStack(stack);
    insertAtBottom(stack, temp);
}

private static void insertAtBottom(Stack<Integer> stack, int value) {
    if (stack.isEmpty()) {
        stack.push(value);
        return;
    }
    
    int temp = stack.pop();
    insertAtBottom(stack, value);
    stack.push(temp);
}

// Example: [1, 2, 3, 4] → [4, 3, 2, 1]
```

## 3. Sort Stack

```java
public static void sortStack(Stack<Integer> stack) {
    if (stack.isEmpty()) return;
    
    int temp = stack.pop();
    sortStack(stack);
    sortedInsert(stack, temp);
}

private static void sortedInsert(Stack<Integer> stack, int value) {
    if (stack.isEmpty() || value > stack.peek()) {
        stack.push(value);
        return;
    }
    
    int temp = stack.pop();
    sortedInsert(stack, value);
    stack.push(temp);
}

// Example: [5, 2, 8, 1] → [1, 2, 5, 8]
```

---

# Common Problems

## Problem 1: Valid Parentheses

```java
public static boolean isValidParentheses(String s) {
    Stack<Character> stack = new Stack<>();
    
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;
            
            char top = stack.pop();
            if ((c == ')' && top != '(') ||
                (c == '}' && top != '{') ||
                (c == ']' && top != '[')) {
                return false;
            }
        }
    }
    
    return stack.isEmpty();
}

// Examples:
// "()" → true
// "()[]{}" → true
// "(]" → false
// "({[]})" → true
```

## Problem 2: Next Greater Element

```java
public static int[] nextGreaterElement(int[] arr) {
    int n = arr.length;
    int[] result = new int[n];
    Stack<Integer> stack = new Stack<>();
    
    // Traverse from right to left
    for (int i = n - 1; i >= 0; i--) {
        // Pop smaller elements
        while (!stack.isEmpty() && stack.peek() <= arr[i]) {
            stack.pop();
        }
        
        // Set result
        result[i] = stack.isEmpty() ? -1 : stack.peek();
        
        // Push current element
        stack.push(arr[i]);
    }
    
    return result;
}

// Example: [4, 5, 2, 10, 8]
// Result:  [5, 10, 10, -1, -1]

// Visual:
// 4 → next greater = 5
// 5 → next greater = 10
// 2 → next greater = 10
// 10 → no greater = -1
// 8 → no greater = -1
```

## Problem 3: Evaluate Postfix Expression

```java
public static int evaluatePostfix(String expression) {
    Stack<Integer> stack = new Stack<>();
    
    for (char c : expression.toCharArray()) {
        if (Character.isDigit(c)) {
            stack.push(c - '0');
        } else {
            int b = stack.pop();
            int a = stack.pop();
            
            switch (c) {
                case '+': stack.push(a + b); break;
                case '-': stack.push(a - b); break;
                case '*': stack.push(a * b); break;
                case '/': stack.push(a / b); break;
            }
        }
    }
    
    return stack.pop();
}

// Example: "231*+9-"
// Step by step:
// Push: 2, 3, 1
// *: pop 1,3 → push 3
// +: pop 3,2 → push 5
// Push: 9
// -: pop 9,5 → push -4
// Result: -4
```

## Problem 4: Largest Rectangle in Histogram

```java
public static int largestRectangle(int[] heights) {
    Stack<Integer> stack = new Stack<>();
    int maxArea = 0;
    int i = 0;
    
    while (i < heights.length) {
        if (stack.isEmpty() || heights[i] >= heights[stack.peek()]) {
            stack.push(i++);
        } else {
            int top = stack.pop();
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            int area = heights[top] * width;
            maxArea = Math.max(maxArea, area);
        }
    }
    
    while (!stack.isEmpty()) {
        int top = stack.pop();
        int width = stack.isEmpty() ? i : i - stack.peek() - 1;
        int area = heights[top] * width;
        maxArea = Math.max(maxArea, area);
    }
    
    return maxArea;
}

// Example: [2, 1, 5, 6, 2, 3]
// Result: 10 (heights 5,6 with width 2)
```

## Problem 5: Stock Span Problem

```java
public static int[] stockSpan(int[] prices) {
    int n = prices.length;
    int[] span = new int[n];
    Stack<Integer> stack = new Stack<>();
    
    for (int i = 0; i < n; i++) {
        // Pop elements while current price is greater
        while (!stack.isEmpty() && prices[stack.peek()] <= prices[i]) {
            stack.pop();
        }
        
        // Calculate span
        span[i] = stack.isEmpty() ? (i + 1) : (i - stack.peek());
        
        // Push current index
        stack.push(i);
    }
    
    return span;
}

// Example: [100, 80, 60, 70, 60, 75, 85]
// Result:  [1, 1, 1, 2, 1, 4, 6]
// 
// Day 0: span = 1 (just today)
// Day 1: 80 < 100, span = 1
// Day 5: 75 > 60,70,60 → span = 4
```

## Problem 6: Implement Queue using Stacks

```java
class QueueUsingStacks {
    private Stack<Integer> stack1;  // For enqueue
    private Stack<Integer> stack2;  // For dequeue
    
    public QueueUsingStacks() {
        stack1 = new Stack<>();
        stack2 = new Stack<>();
    }
    
    // Enqueue - O(1)
    public void enqueue(int value) {
        stack1.push(value);
    }
    
    // Dequeue - O(n) worst case, O(1) amortized
    public int dequeue() {
        if (stack2.isEmpty()) {
            while (!stack1.isEmpty()) {
                stack2.push(stack1.pop());
            }
        }
        
        if (stack2.isEmpty()) {
            System.out.println("Queue is empty");
            return -1;
        }
        
        return stack2.pop();
    }
}

// Visual:
// Enqueue: 1, 2, 3
// stack1: [1, 2, 3] (top = 3)
//
// Dequeue:
// Transfer to stack2: [3, 2, 1] (top = 1)
// Pop from stack2: 1
```

---

# Applications

## 1. Function Call Stack

```java
public static void functionA() {
    System.out.println("Function A");
    functionB();
}

public static void functionB() {
    System.out.println("Function B");
    functionC();
}

public static void functionC() {
    System.out.println("Function C");
}

// Call Stack:
// functionA()
// └─ functionB()
//    └─ functionC()
//       └─ return
//    └─ return
// └─ return
```

## 2. Undo/Redo Functionality

```java
class TextEditor {
    private Stack<String> undoStack = new Stack<>();
    private Stack<String> redoStack = new Stack<>();
    private String currentText = "";
    
    public void type(String text) {
        undoStack.push(currentText);
        currentText += text;
        redoStack.clear();
    }
    
    public void undo() {
        if (!undoStack.isEmpty()) {
            redoStack.push(currentText);
            currentText = undoStack.pop();
        }
    }
    
    public void redo() {
        if (!redoStack.isEmpty()) {
            undoStack.push(currentText);
            currentText = redoStack.pop();
        }
    }
}
```

## 3. Browser History

```java
class BrowserHistory {
    private Stack<String> backStack = new Stack<>();
    private Stack<String> forwardStack = new Stack<>();
    private String currentPage;
    
    public void visit(String url) {
        if (currentPage != null) {
            backStack.push(currentPage);
        }
        currentPage = url;
        forwardStack.clear();
    }
    
    public void back() {
        if (!backStack.isEmpty()) {
            forwardStack.push(currentPage);
            currentPage = backStack.pop();
        }
    }
    
    public void forward() {
        if (!forwardStack.isEmpty()) {
            backStack.push(currentPage);
            currentPage = forwardStack.pop();
        }
    }
}
```

## 4. Expression Conversion

```java
// Infix to Postfix
public static String infixToPostfix(String infix) {
    StringBuilder postfix = new StringBuilder();
    Stack<Character> stack = new Stack<>();
    
    for (char c : infix.toCharArray()) {
        if (Character.isLetterOrDigit(c)) {
            postfix.append(c);
        } else if (c == '(') {
            stack.push(c);
        } else if (c == ')') {
            while (!stack.isEmpty() && stack.peek() != '(') {
                postfix.append(stack.pop());
            }
            stack.pop(); // Remove '('
        } else {
            while (!stack.isEmpty() && precedence(c) <= precedence(stack.peek())) {
                postfix.append(stack.pop());
            }
            stack.push(c);
        }
    }
    
    while (!stack.isEmpty()) {
        postfix.append(stack.pop());
    }
    
    return postfix.toString();
}

private static int precedence(char op) {
    switch (op) {
        case '+':
        case '-': return 1;
        case '*':
        case '/': return 2;
        case '^': return 3;
    }
    return -1;
}

// Example: "A+B*C" → "ABC*+"
```

---

## Time Complexity Summary

| Operation | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Search | O(n) | O(1) |

---

## Quick Reference

```java
// Array implementation
Stack stack = new Stack(10);
stack.push(10);
int value = stack.pop();
int top = stack.peek();

// Java Collections
Stack<Integer> javaStack = new Stack<>();
javaStack.push(10);
javaStack.pop();
javaStack.peek();
javaStack.isEmpty();
javaStack.size();

// Common operations
boolean valid = isValidParentheses("()[]{}");
int[] nextGreater = nextGreaterElement(arr);
int result = evaluatePostfix("23*5+");
```

---

**Key Takeaways:**
- 🎯 **LIFO** - Last In First Out
- 🎯 **O(1)** push, pop, peek operations
- 🎯 Used for **function calls**, **undo/redo**, **expression evaluation**
- 🎯 **Two stacks** can implement a queue
- 🎯 Perfect for **backtracking** problems
- 🎯 Essential for **DFS** traversal
