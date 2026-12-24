# Linked List in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Linked List?](#what-is-a-linked-list)
2. [Types of Linked Lists](#types-of-linked-lists)
3. [Implementation](#implementation)
4. [Common Operations](#common-operations)
5. [Common Problems](#common-problems)
6. [Array vs Linked List](#array-vs-linked-list)

---

# What is a Linked List?

A **Linked List** is a linear data structure where elements are stored in **nodes**. Each node contains:
- **Data** - the actual value
- **Next** - reference to the next node

**Visual Representation:**
```
Singly Linked List:
┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐
│ 10 │●─┼──→│ 20 │●─┼──→│ 30 │●─┼──→│ 40 │ ║
└──────┘    └──────┘    └──────┘    └──────┘
  head                                 tail → null
  
Node structure:
┌─────────────┐
│  data: 10   │
│  next: ●────┼──→ (next node)
└─────────────┘
```

**Key Points:**
- ✅ Dynamic size (grows/shrinks as needed)
- ✅ Easy insertion/deletion
- ✅ No wasted memory
- ❌ No direct access (must traverse)
- ❌ Extra memory for pointers

---

# Types of Linked Lists

## 1. Singly Linked List
```
┌────┐    ┌────┐    ┌────┐    ┌────┐
│ 10 │●──→│ 20 │●──→│ 30 │●──→│ 40 │ ║
└────┘    └────┘    └────┘    └────┘
  One direction only →
```

## 2. Doubly Linked List
```
     ┌────┐    ┌────┐    ┌────┐    ┌────┐
  ║ ●│ 10 │●←─→●│ 20 │●←─→●│ 30 │●←─→●│ 40 │ ║
     └────┘    └────┘    └────┘    └────┘
     ← Both directions →
```

## 3. Circular Linked List
```
     ┌────┐    ┌────┐    ┌────┐    ┌────┐
   ┌→│ 10 │●──→│ 20 │●──→│ 30 │●──→│ 40 │●─┐
   │ └────┘    └────┘    └────┘    └────┘  │
   └──────────────────────────────────────────┘
   Last node points back to first
```

---

# Implementation

## Singly Linked List

```java
class Node {
    int data;
    Node next;
    
    public Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class LinkedList {
    private Node head;
    
    public LinkedList() {
        this.head = null;
    }
    
    // Insert at beginning - O(1)
    public void insertAtBeginning(int data) {
        Node newNode = new Node(data);
        newNode.next = head;
        head = newNode;
    }
    
    // Insert at end - O(n)
    public void insertAtEnd(int data) {
        Node newNode = new Node(data);
        
        if (head == null) {
            head = newNode;
            return;
        }
        
        Node current = head;
        while (current.next != null) {
            current = current.next;
        }
        current.next = newNode;
    }
    
    // Insert at position - O(n)
    public void insertAtPosition(int data, int position) {
        if (position == 0) {
            insertAtBeginning(data);
            return;
        }
        
        Node newNode = new Node(data);
        Node current = head;
        
        for (int i = 0; i < position - 1 && current != null; i++) {
            current = current.next;
        }
        
        if (current == null) {
            System.out.println("Position out of bounds");
            return;
        }
        
        newNode.next = current.next;
        current.next = newNode;
    }
    
    // Delete from beginning - O(1)
    public void deleteFromBeginning() {
        if (head == null) {
            System.out.println("List is empty");
            return;
        }
        head = head.next;
    }
    
    // Delete from end - O(n)
    public void deleteFromEnd() {
        if (head == null) {
            System.out.println("List is empty");
            return;
        }
        
        if (head.next == null) {
            head = null;
            return;
        }
        
        Node current = head;
        while (current.next.next != null) {
            current = current.next;
        }
        current.next = null;
    }
    
    // Delete specific value - O(n)
    public void deleteValue(int value) {
        if (head == null) return;
        
        if (head.data == value) {
            head = head.next;
            return;
        }
        
        Node current = head;
        while (current.next != null && current.next.data != value) {
            current = current.next;
        }
        
        if (current.next != null) {
            current.next = current.next.next;
        }
    }
    
    // Search - O(n)
    public boolean search(int value) {
        Node current = head;
        while (current != null) {
            if (current.data == value) {
                return true;
            }
            current = current.next;
        }
        return false;
    }
    
    // Display - O(n)
    public void display() {
        if (head == null) {
            System.out.println("List is empty");
            return;
        }
        
        Node current = head;
        while (current != null) {
            System.out.print(current.data + " -> ");
            current = current.next;
        }
        System.out.println("null");
    }
    
    // Get size - O(n)
    public int size() {
        int count = 0;
        Node current = head;
        while (current != null) {
            count++;
            current = current.next;
        }
        return count;
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        LinkedList list = new LinkedList();
        
        list.insertAtEnd(10);
        list.insertAtEnd(20);
        list.insertAtEnd(30);
        list.insertAtBeginning(5);
        
        list.display();  // 5 -> 10 -> 20 -> 30 -> null
        
        System.out.println("Size: " + list.size());  // 4
        System.out.println("Search 20: " + list.search(20));  // true
        
        list.deleteValue(20);
        list.display();  // 5 -> 10 -> 30 -> null
    }
}
```

## Doubly Linked List

```java
class DNode {
    int data;
    DNode prev;
    DNode next;
    
    public DNode(int data) {
        this.data = data;
        this.prev = null;
        this.next = null;
    }
}

class DoublyLinkedList {
    private DNode head;
    private DNode tail;
    
    // Insert at beginning - O(1)
    public void insertAtBeginning(int data) {
        DNode newNode = new DNode(data);
        
        if (head == null) {
            head = tail = newNode;
            return;
        }
        
        newNode.next = head;
        head.prev = newNode;
        head = newNode;
    }
    
    // Insert at end - O(1)
    public void insertAtEnd(int data) {
        DNode newNode = new DNode(data);
        
        if (tail == null) {
            head = tail = newNode;
            return;
        }
        
        tail.next = newNode;
        newNode.prev = tail;
        tail = newNode;
    }
    
    // Display forward - O(n)
    public void displayForward() {
        DNode current = head;
        while (current != null) {
            System.out.print(current.data + " <-> ");
            current = current.next;
        }
        System.out.println("null");
    }
    
    // Display backward - O(n)
    public void displayBackward() {
        DNode current = tail;
        while (current != null) {
            System.out.print(current.data + " <-> ");
            current = current.prev;
        }
        System.out.println("null");
    }
}
```

---

# Common Operations

## 1. Reverse Linked List

```java
public void reverse() {
    Node prev = null;
    Node current = head;
    Node next = null;
    
    while (current != null) {
        next = current.next;    // Store next
        current.next = prev;    // Reverse link
        prev = current;         // Move prev forward
        current = next;         // Move current forward
    }
    
    head = prev;
}

// Visual:
// Before: 10 -> 20 -> 30 -> null
// After:  30 -> 20 -> 10 -> null
```

## 2. Find Middle Element

```java
public int findMiddle() {
    if (head == null) return -1;
    
    Node slow = head;
    Node fast = head;
    
    // Fast moves 2x speed of slow
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    return slow.data;
}

// When fast reaches end, slow is at middle
```

## 3. Detect Cycle

```java
public boolean hasCycle() {
    if (head == null) return false;
    
    Node slow = head;
    Node fast = head;
    
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        
        if (slow == fast) {
            return true;  // Cycle detected
        }
    }
    
    return false;
}
```

## 4. Remove Duplicates (Sorted List)

```java
public void removeDuplicates() {
    Node current = head;
    
    while (current != null && current.next != null) {
        if (current.data == current.next.data) {
            current.next = current.next.next;
        } else {
            current = current.next;
        }
    }
}

// Example: 10 -> 10 -> 20 -> 20 -> 30
// Result:  10 -> 20 -> 30
```

---

# Common Problems

## Problem 1: Nth Node from End

```java
public int getNthFromEnd(int n) {
    Node first = head;
    Node second = head;
    
    // Move first n steps ahead
    for (int i = 0; i < n; i++) {
        if (first == null) return -1;
        first = first.next;
    }
    
    // Move both until first reaches end
    while (first != null) {
        first = first.next;
        second = second.next;
    }
    
    return second.data;
}

// Example: 10 -> 20 -> 30 -> 40 -> 50
// 2nd from end = 40
```

## Problem 2: Merge Two Sorted Lists

```java
public static Node mergeSortedLists(Node list1, Node list2) {
    Node dummy = new Node(0);
    Node current = dummy;
    
    while (list1 != null && list2 != null) {
        if (list1.data <= list2.data) {
            current.next = list1;
            list1 = list1.next;
        } else {
            current.next = list2;
            list2 = list2.next;
        }
        current = current.next;
    }
    
    // Attach remaining nodes
    current.next = (list1 != null) ? list1 : list2;
    
    return dummy.next;
}

// List1: 10 -> 30 -> 50
// List2: 20 -> 40 -> 60
// Result: 10 -> 20 -> 30 -> 40 -> 50 -> 60
```

## Problem 3: Check Palindrome

```java
public boolean isPalindrome() {
    if (head == null || head.next == null) return true;
    
    // Find middle
    Node slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // Reverse second half
    Node secondHalf = reverseList(slow.next);
    Node firstHalf = head;
    
    // Compare both halves
    while (secondHalf != null) {
        if (firstHalf.data != secondHalf.data) {
            return false;
        }
        firstHalf = firstHalf.next;
        secondHalf = secondHalf.next;
    }
    
    return true;
}

private Node reverseList(Node head) {
    Node prev = null;
    while (head != null) {
        Node next = head.next;
        head.next = prev;
        prev = head;
        head = next;
    }
    return prev;
}

// Example: 1 -> 2 -> 3 -> 2 -> 1 → true
```

## Problem 4: Remove Loop

```java
public void removeLoop() {
    Node slow = head, fast = head;
    
    // Detect loop
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) break;
    }
    
    if (slow != fast) return;  // No loop
    
    // Find start of loop
    slow = head;
    while (slow.next != fast.next) {
        slow = slow.next;
        fast = fast.next;
    }
    
    // Remove loop
    fast.next = null;
}
```

## Problem 5: Add Two Numbers

```java
// Lists represent numbers in reverse order
// 342 represented as: 2 -> 4 -> 3
public static Node addTwoNumbers(Node l1, Node l2) {
    Node dummy = new Node(0);
    Node current = dummy;
    int carry = 0;
    
    while (l1 != null || l2 != null || carry != 0) {
        int sum = carry;
        
        if (l1 != null) {
            sum += l1.data;
            l1 = l1.next;
        }
        
        if (l2 != null) {
            sum += l2.data;
            l2 = l2.next;
        }
        
        carry = sum / 10;
        current.next = new Node(sum % 10);
        current = current.next;
    }
    
    return dummy.next;
}

// Example:
// L1: 2 -> 4 -> 3 (342)
// L2: 5 -> 6 -> 4 (465)
// Result: 7 -> 0 -> 8 (807)
```

---

# Array vs Linked List

| Feature | Array | Linked List |
|---------|-------|-------------|
| **Size** | Fixed | Dynamic |
| **Memory** | Contiguous | Scattered |
| **Access** | O(1) by index | O(n) traversal |
| **Insert at beginning** | O(n) | O(1) |
| **Insert at end** | O(1) | O(n) or O(1)* |
| **Delete** | O(n) | O(1) if node known |
| **Memory overhead** | None | Extra for pointers |
| **Cache performance** | Better | Worse |

*O(1) if tail pointer is maintained

## When to Use Linked List

**Use Linked List when:**
- ✅ Frequent insertions/deletions
- ✅ Unknown size
- ✅ No random access needed
- ✅ Implementing stack/queue

**Use Array when:**
- ✅ Fixed size
- ✅ Random access needed
- ✅ Cache performance matters
- ✅ Less memory overhead preferred

---

## Time Complexity Summary

| Operation | Time Complexity |
|-----------|----------------|
| Insert at beginning | O(1) |
| Insert at end | O(n) |
| Insert at position | O(n) |
| Delete from beginning | O(1) |
| Delete from end | O(n) |
| Delete specific value | O(n) |
| Search | O(n) |
| Access by index | O(n) |
| Reverse | O(n) |

---

## Java Collections LinkedList

```java
import java.util.LinkedList;

// Java provides built-in LinkedList
LinkedList<Integer> list = new LinkedList<>();

// Add elements
list.add(10);           // Add at end
list.addFirst(5);       // Add at beginning
list.addLast(20);       // Add at end
list.add(1, 15);        // Add at index

// Remove elements
list.remove();          // Remove first
list.removeFirst();
list.removeLast();
list.remove(Integer.valueOf(15));  // Remove value

// Access elements
int first = list.getFirst();
int last = list.getLast();
int element = list.get(2);

// Check
boolean contains = list.contains(10);
int size = list.size();
boolean isEmpty = list.isEmpty();

// Iterate
for (int num : list) {
    System.out.println(num);
}
```

---

## Quick Reference

```java
// Node structure
class Node {
    int data;
    Node next;
}

// Create
LinkedList list = new LinkedList();

// Insert
list.insertAtBeginning(10);  // O(1)
list.insertAtEnd(20);         // O(n)
list.insertAtPosition(15, 1); // O(n)

// Delete
list.deleteFromBeginning();   // O(1)
list.deleteFromEnd();         // O(n)
list.deleteValue(15);         // O(n)

// Operations
list.reverse();               // O(n)
int middle = list.findMiddle(); // O(n)
boolean hasCycle = list.hasCycle(); // O(n)

// Java built-in
LinkedList<Integer> javaList = new LinkedList<>();
javaList.add(10);
javaList.addFirst(5);
javaList.removeLast();
```

---

**Key Takeaways:**
- 🎯 **Dynamic size** - grows/shrinks as needed
- 🎯 **Fast insertion/deletion** at beginning - O(1)
- 🎯 **No random access** - must traverse
- 🎯 **Extra memory** for next pointers
- 🎯 **Two pointers technique** solves many problems
- 🎯 **Doubly linked** allows bidirectional traversal
