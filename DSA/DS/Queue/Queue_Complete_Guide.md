# Queue in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Queue?](#what-is-a-queue)
2. [Types of Queues](#types-of-queues)
3. [Implementation](#implementation)
4. [Common Operations](#common-operations)
5. [Common Problems](#common-problems)
6. [Applications](#applications)

---

# What is a Queue?

A **Queue** is a linear data structure that follows **FIFO** (First In First Out) principle.

**Visual Representation:**
```
Queue Operations:

ENQUEUE (Add at rear)              DEQUEUE (Remove from front)
         ↓                                    ↑
    ┌─────────────────────────┐         ┌─────────────────────────┐
    │  10  │  20  │  30  │  40 │         │  10  │  20  │  30  │  40 │
    └─────────────────────────┘         └─────────────────────────┘
     ↑                       ↑            removed ↑               ↑
   front                   rear                 front          rear

Like a line at ticket counter:
- First person in line is served first
- New person joins at the end
```

**Key Operations:**
- **Enqueue** - Add element at rear - O(1)
- **Dequeue** - Remove element from front - O(1)
- **Peek/Front** - View front element - O(1)
- **isEmpty** - Check if empty - O(1)

---

# Types of Queues

## 1. Simple Queue (Linear Queue)
```
Front → [10][20][30][40] ← Rear
Add at rear, remove from front
```

## 2. Circular Queue
```
        [10]
      ↗     ↘
   [40]      [20]
      ↖     ↙
        [30]
When rear reaches end, it wraps to beginning
```

## 3. Priority Queue
```
Elements ordered by priority, not insertion order
High priority dequeued first
[High] [Medium] [Medium] [Low]
```

## 4. Double Ended Queue (Deque)
```
← Can add/remove from both ends →
[10][20][30][40]
 ↕              ↕
front          rear
```

---

# Implementation

## Using Array (Circular Queue)

```java
class Queue {
    private int[] arr;
    private int front;
    private int rear;
    private int size;
    private int capacity;
    
    public Queue(int capacity) {
        this.capacity = capacity;
        arr = new int[capacity];
        front = 0;
        rear = -1;
        size = 0;
    }
    
    // Enqueue - O(1)
    public void enqueue(int value) {
        if (isFull()) {
            System.out.println("Queue is full!");
            return;
        }
        
        rear = (rear + 1) % capacity;  // Circular increment
        arr[rear] = value;
        size++;
    }
    
    // Dequeue - O(1)
    public int dequeue() {
        if (isEmpty()) {
            System.out.println("Queue is empty!");
            return -1;
        }
        
        int value = arr[front];
        front = (front + 1) % capacity;  // Circular increment
        size--;
        return value;
    }
    
    // Peek - O(1)
    public int peek() {
        if (isEmpty()) {
            System.out.println("Queue is empty!");
            return -1;
        }
        return arr[front];
    }
    
    // Check if empty - O(1)
    public boolean isEmpty() {
        return size == 0;
    }
    
    // Check if full - O(1)
    public boolean isFull() {
        return size == capacity;
    }
    
    // Get size - O(1)
    public int size() {
        return size;
    }
    
    // Display - O(n)
    public void display() {
        if (isEmpty()) {
            System.out.println("Queue is empty");
            return;
        }
        
        System.out.print("Queue: ");
        for (int i = 0; i < size; i++) {
            int index = (front + i) % capacity;
            System.out.print(arr[index] + " ");
        }
        System.out.println();
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Queue queue = new Queue(5);
        
        queue.enqueue(10);
        queue.enqueue(20);
        queue.enqueue(30);
        
        queue.display();  // Queue: 10 20 30
        
        System.out.println("Front: " + queue.peek());     // 10
        System.out.println("Dequeued: " + queue.dequeue());  // 10
        
        queue.display();  // Queue: 20 30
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

class QueueLL {
    private Node front;
    private Node rear;
    private int size;
    
    public QueueLL() {
        front = rear = null;
        size = 0;
    }
    
    // Enqueue - O(1)
    public void enqueue(int value) {
        Node newNode = new Node(value);
        
        if (rear == null) {
            front = rear = newNode;
        } else {
            rear.next = newNode;
            rear = newNode;
        }
        size++;
    }
    
    // Dequeue - O(1)
    public int dequeue() {
        if (isEmpty()) {
            System.out.println("Queue is empty!");
            return -1;
        }
        
        int value = front.data;
        front = front.next;
        
        if (front == null) {
            rear = null;
        }
        
        size--;
        return value;
    }
    
    // Peek - O(1)
    public int peek() {
        if (isEmpty()) {
            System.out.println("Queue is empty!");
            return -1;
        }
        return front.data;
    }
    
    // Check if empty - O(1)
    public boolean isEmpty() {
        return front == null;
    }
    
    // Get size - O(1)
    public int size() {
        return size;
    }
}
```

## Using Java Collections

```java
import java.util.Queue;
import java.util.LinkedList;

// Queue is interface, LinkedList implements it
Queue<Integer> queue = new LinkedList<>();

// Add elements
queue.offer(10);    // Returns false if queue is full
queue.add(20);      // Throws exception if queue is full

// Remove elements
int value = queue.poll();   // Returns null if empty
int value2 = queue.remove(); // Throws exception if empty

// Peek
int front = queue.peek();    // Returns null if empty
int front2 = queue.element(); // Throws exception if empty

// Check
boolean empty = queue.isEmpty();
int size = queue.size();
```

---

# Common Operations

## 1. Reverse Queue

```java
public static void reverseQueue(Queue<Integer> queue) {
    Stack<Integer> stack = new Stack<>();
    
    // Push all elements to stack
    while (!queue.isEmpty()) {
        stack.push(queue.poll());
    }
    
    // Pop from stack and enqueue
    while (!stack.isEmpty()) {
        queue.offer(stack.pop());
    }
}

// Example: [10, 20, 30, 40] → [40, 30, 20, 10]
```

## 2. Generate Binary Numbers

```java
public static void generateBinaryNumbers(int n) {
    Queue<String> queue = new LinkedList<>();
    queue.offer("1");
    
    for (int i = 0; i < n; i++) {
        String current = queue.poll();
        System.out.println(current);
        
        queue.offer(current + "0");
        queue.offer(current + "1");
    }
}

// Output for n=5:
// 1, 10, 11, 100, 101
```

## 3. Implement Stack using Queues

```java
class StackUsingQueues {
    private Queue<Integer> q1;
    private Queue<Integer> q2;
    
    public StackUsingQueues() {
        q1 = new LinkedList<>();
        q2 = new LinkedList<>();
    }
    
    // Push - O(n)
    public void push(int value) {
        // Add to q2
        q2.offer(value);
        
        // Move all from q1 to q2
        while (!q1.isEmpty()) {
            q2.offer(q1.poll());
        }
        
        // Swap q1 and q2
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
    }
    
    // Pop - O(1)
    public int pop() {
        if (q1.isEmpty()) {
            System.out.println("Stack is empty");
            return -1;
        }
        return q1.poll();
    }
    
    // Top - O(1)
    public int top() {
        if (q1.isEmpty()) {
            System.out.println("Stack is empty");
            return -1;
        }
        return q1.peek();
    }
}
```

---

# Common Problems

## Problem 1: First Non-Repeating Character in Stream

```java
public static void firstNonRepeating(String stream) {
    Queue<Character> queue = new LinkedList<>();
    int[] freq = new int[26];
    
    for (char c : stream.toCharArray()) {
        // Add to queue
        queue.offer(c);
        
        // Update frequency
        freq[c - 'a']++;
        
        // Remove repeated characters from front
        while (!queue.isEmpty() && freq[queue.peek() - 'a'] > 1) {
            queue.poll();
        }
        
        // Print first non-repeating or -1
        if (queue.isEmpty()) {
            System.out.print("-1 ");
        } else {
            System.out.print(queue.peek() + " ");
        }
    }
}

// Input: "aabccb"
// Output: a -1 b b b -1
```

## Problem 2: Sliding Window Maximum

```java
public static int[] maxSlidingWindow(int[] arr, int k) {
    int n = arr.length;
    int[] result = new int[n - k + 1];
    Deque<Integer> deque = new LinkedList<>();
    
    for (int i = 0; i < n; i++) {
        // Remove elements outside window
        if (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
            deque.pollFirst();
        }
        
        // Remove smaller elements from rear
        while (!deque.isEmpty() && arr[deque.peekLast()] < arr[i]) {
            deque.pollLast();
        }
        
        deque.offerLast(i);
        
        // Add to result when window is complete
        if (i >= k - 1) {
            result[i - k + 1] = arr[deque.peekFirst()];
        }
    }
    
    return result;
}

// Example: arr=[1,3,-1,-3,5,3,6,7], k=3
// Result: [3,3,5,5,6,7]
```

## Problem 3: Circular Tour (Gas Station)

```java
public static int circularTour(int[] gas, int[] cost) {
    int n = gas.length;
    int totalGas = 0;
    int totalCost = 0;
    int currentGas = 0;
    int start = 0;
    
    for (int i = 0; i < n; i++) {
        totalGas += gas[i];
        totalCost += cost[i];
        currentGas += gas[i] - cost[i];
        
        if (currentGas < 0) {
            start = i + 1;
            currentGas = 0;
        }
    }
    
    return (totalGas >= totalCost) ? start : -1;
}

// gas  = [1, 2, 3, 4, 5]
// cost = [3, 4, 5, 1, 2]
// Output: 3 (start from index 3)
```

## Problem 4: Rotten Oranges

```java
public static int orangesRotting(int[][] grid) {
    int rows = grid.length;
    int cols = grid[0].length;
    Queue<int[]> queue = new LinkedList<>();
    int fresh = 0;
    
    // Add all rotten oranges to queue
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (grid[i][j] == 2) {
                queue.offer(new int[]{i, j});
            } else if (grid[i][j] == 1) {
                fresh++;
            }
        }
    }
    
    if (fresh == 0) return 0;
    
    int minutes = 0;
    int[][] directions = {{-1,0}, {1,0}, {0,-1}, {0,1}};
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        
        for (int i = 0; i < size; i++) {
            int[] cell = queue.poll();
            int row = cell[0];
            int col = cell[1];
            
            for (int[] dir : directions) {
                int newRow = row + dir[0];
                int newCol = col + dir[1];
                
                if (newRow >= 0 && newRow < rows && 
                    newCol >= 0 && newCol < cols && 
                    grid[newRow][newCol] == 1) {
                    
                    grid[newRow][newCol] = 2;
                    queue.offer(new int[]{newRow, newCol});
                    fresh--;
                }
            }
        }
        minutes++;
    }
    
    return fresh == 0 ? minutes - 1 : -1;
}

// Grid:
// 2 1 1
// 1 1 0
// 0 1 1
// Output: 4 (minutes to rot all)
```

## Problem 5: Level Order Traversal (Tree)

```java
public static void levelOrder(TreeNode root) {
    if (root == null) return;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            System.out.print(node.val + " ");
            
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        System.out.println();
    }
}

// Tree:
//       1
//      / \
//     2   3
//    / \
//   4   5
// Output:
// 1
// 2 3
// 4 5
```

---

# Applications

## 1. BFS (Breadth First Search)

```java
public static void bfs(int[][] graph, int start) {
    boolean[] visited = new boolean[graph.length];
    Queue<Integer> queue = new LinkedList<>();
    
    visited[start] = true;
    queue.offer(start);
    
    while (!queue.isEmpty()) {
        int node = queue.poll();
        System.out.print(node + " ");
        
        for (int neighbor : graph[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(neighbor);
            }
        }
    }
}
```

## 2. Task Scheduling

```java
class Task {
    String name;
    int priority;
    
    public Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}

class TaskScheduler {
    private PriorityQueue<Task> queue;
    
    public TaskScheduler() {
        queue = new PriorityQueue<>((a, b) -> b.priority - a.priority);
    }
    
    public void addTask(String name, int priority) {
        queue.offer(new Task(name, priority));
    }
    
    public Task getNextTask() {
        return queue.poll();
    }
}
```

## 3. Print Queue

```java
class PrintJob {
    String document;
    int pages;
    
    public PrintJob(String document, int pages) {
        this.document = document;
        this.pages = pages;
    }
}

class PrintQueue {
    private Queue<PrintJob> queue = new LinkedList<>();
    
    public void addJob(String document, int pages) {
        queue.offer(new PrintJob(document, pages));
        System.out.println("Added: " + document);
    }
    
    public void processPrint() {
        if (queue.isEmpty()) {
            System.out.println("No jobs in queue");
            return;
        }
        
        PrintJob job = queue.poll();
        System.out.println("Printing: " + job.document + 
                          " (" + job.pages + " pages)");
    }
}
```

---

## Priority Queue in Java

```java
import java.util.PriorityQueue;
import java.util.Collections;

// Min Heap (default)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(5);
minHeap.offer(2);
minHeap.offer(8);
System.out.println(minHeap.poll());  // 2

// Max Heap
PriorityQueue<Integer> maxHeap = 
    new PriorityQueue<>(Collections.reverseOrder());
maxHeap.offer(5);
maxHeap.offer(2);
maxHeap.offer(8);
System.out.println(maxHeap.poll());  // 8

// Custom objects
class Task {
    String name;
    int priority;
}

PriorityQueue<Task> tasks = new PriorityQueue<>(
    (a, b) -> b.priority - a.priority
);
```

---

## Time Complexity Summary

| Operation | Time Complexity |
|-----------|----------------|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Search | O(n) |

---

## Quick Reference

```java
// Array implementation
Queue queue = new Queue(10);
queue.enqueue(10);
int value = queue.dequeue();
int front = queue.peek();

// Java Collections
Queue<Integer> q = new LinkedList<>();
q.offer(10);        // Add
q.poll();           // Remove
q.peek();           // View front
q.isEmpty();
q.size();

// Priority Queue
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(10);
pq.poll();          // Removes smallest

// Deque (Double ended)
Deque<Integer> deque = new LinkedList<>();
deque.offerFirst(10);
deque.offerLast(20);
deque.pollFirst();
deque.pollLast();
```

---

**Key Takeaways:**
- 🎯 **FIFO** - First In First Out
- 🎯 **O(1)** enqueue and dequeue operations
- 🎯 Used for **BFS**, **level order traversal**
- 🎯 Perfect for **scheduling**, **buffering**
- 🎯 **Circular queue** prevents wasted space
- 🎯 **Priority queue** for task scheduling
