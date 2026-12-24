# Heap in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Heap?](#what-is-a-heap)
2. [Types of Heaps](#types-of-heaps)
3. [Implementation](#implementation)
4. [Heap Operations](#heap-operations)
5. [Common Problems](#common-problems)
6. [Applications](#applications)

---

# What is a Heap?

A **Heap** is a complete binary tree that satisfies the **heap property**.

**Visual Representation:**
```
Min Heap:                Max Heap:
    10                       90
   /  \                     /  \
  20   30                  70   80
 / \   /                  / \   /
40 50 60                 50 60 40

Property:                Property:
Parent ≤ Children        Parent ≥ Children
```

**Key Properties:**
- ✅ Complete binary tree (filled left to right)
- ✅ Min Heap: Parent ≤ Children
- ✅ Max Heap: Parent ≥ Children
- ✅ Root is minimum (Min Heap) or maximum (Max Heap)
- ✅ Efficient insert/delete: O(log n)

**Array Representation:**
```
Heap:      10
          /  \
         20   30
        / \   /
       40 50 60

Array: [10, 20, 30, 40, 50, 60]
Index:  0   1   2   3   4   5

For index i:
- Parent: (i-1)/2
- Left Child: 2*i + 1
- Right Child: 2*i + 2
```

---

# Types of Heaps

## 1. Min Heap
```
      1          Root = Minimum
     / \
    3   2
   / \
  5   4

Every parent ≤ children
```

## 2. Max Heap
```
      9          Root = Maximum
     / \
    7   8
   / \
  3   5

Every parent ≥ children
```

---

# Implementation

## Min Heap Implementation

```java
class MinHeap {
    private int[] heap;
    private int size;
    private int capacity;
    
    public MinHeap(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        heap = new int[capacity];
    }
    
    // Helper methods
    private int parent(int i) { return (i - 1) / 2; }
    private int leftChild(int i) { return 2 * i + 1; }
    private int rightChild(int i) { return 2 * i + 2; }
    
    private void swap(int i, int j) {
        int temp = heap[i];
        heap[i] = heap[j];
        heap[j] = temp;
    }
    
    // Insert - O(log n)
    public void insert(int value) {
        if (size == capacity) {
            System.out.println("Heap is full!");
            return;
        }
        
        // Insert at end
        heap[size] = value;
        int current = size;
        size++;
        
        // Bubble up
        while (current > 0 && heap[current] < heap[parent(current)]) {
            swap(current, parent(current));
            current = parent(current);
        }
    }
    
    // Extract minimum - O(log n)
    public int extractMin() {
        if (size == 0) {
            System.out.println("Heap is empty!");
            return -1;
        }
        
        int min = heap[0];
        heap[0] = heap[size - 1];
        size--;
        
        heapifyDown(0);
        return min;
    }
    
    // Heapify down - O(log n)
    private void heapifyDown(int i) {
        int smallest = i;
        int left = leftChild(i);
        int right = rightChild(i);
        
        if (left < size && heap[left] < heap[smallest]) {
            smallest = left;
        }
        
        if (right < size && heap[right] < heap[smallest]) {
            smallest = right;
        }
        
        if (smallest != i) {
            swap(i, smallest);
            heapifyDown(smallest);
        }
    }
    
    // Peek minimum - O(1)
    public int peek() {
        if (size == 0) {
            System.out.println("Heap is empty!");
            return -1;
        }
        return heap[0];
    }
    
    // Get size - O(1)
    public int size() {
        return size;
    }
    
    // Check if empty - O(1)
    public boolean isEmpty() {
        return size == 0;
    }
    
    // Display heap
    public void display() {
        System.out.print("Heap: ");
        for (int i = 0; i < size; i++) {
            System.out.print(heap[i] + " ");
        }
        System.out.println();
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        MinHeap heap = new MinHeap(10);
        
        heap.insert(10);
        heap.insert(5);
        heap.insert(20);
        heap.insert(1);
        
        heap.display();  // Heap: 1 5 20 10
        
        System.out.println("Min: " + heap.peek());        // 1
        System.out.println("Extract: " + heap.extractMin());  // 1
        
        heap.display();  // Heap: 5 10 20
    }
}
```

## Max Heap Implementation

```java
class MaxHeap {
    private int[] heap;
    private int size;
    private int capacity;
    
    public MaxHeap(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        heap = new int[capacity];
    }
    
    private int parent(int i) { return (i - 1) / 2; }
    private int leftChild(int i) { return 2 * i + 1; }
    private int rightChild(int i) { return 2 * i + 2; }
    
    private void swap(int i, int j) {
        int temp = heap[i];
        heap[i] = heap[j];
        heap[j] = temp;
    }
    
    public void insert(int value) {
        if (size == capacity) return;
        
        heap[size] = value;
        int current = size;
        size++;
        
        // Bubble up (parent should be greater)
        while (current > 0 && heap[current] > heap[parent(current)]) {
            swap(current, parent(current));
            current = parent(current);
        }
    }
    
    public int extractMax() {
        if (size == 0) return -1;
        
        int max = heap[0];
        heap[0] = heap[size - 1];
        size--;
        
        heapifyDown(0);
        return max;
    }
    
    private void heapifyDown(int i) {
        int largest = i;
        int left = leftChild(i);
        int right = rightChild(i);
        
        if (left < size && heap[left] > heap[largest]) {
            largest = left;
        }
        
        if (right < size && heap[right] > heap[largest]) {
            largest = right;
        }
        
        if (largest != i) {
            swap(i, largest);
            heapifyDown(largest);
        }
    }
    
    public int peek() {
        return size > 0 ? heap[0] : -1;
    }
}
```

---

# Heap Operations

## Build Heap from Array - O(n)

```java
public void buildHeap(int[] arr) {
    size = arr.length;
    heap = arr.clone();
    
    // Start from last non-leaf node
    for (int i = (size / 2) - 1; i >= 0; i--) {
        heapifyDown(i);
    }
}

// Example:
// Array: [4, 10, 3, 5, 1]
// After buildHeap: [1, 4, 3, 5, 10]
```

## Heap Sort - O(n log n)

```java
public static void heapSort(int[] arr) {
    int n = arr.length;
    
    // Build max heap
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapify(arr, n, i);
    }
    
    // Extract elements one by one
    for (int i = n - 1; i > 0; i--) {
        // Move current root to end
        int temp = arr[0];
        arr[0] = arr[i];
        arr[i] = temp;
        
        // Heapify reduced heap
        heapify(arr, i, 0);
    }
}

private static void heapify(int[] arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;
    
    if (left < n && arr[left] > arr[largest]) {
        largest = left;
    }
    
    if (right < n && arr[right] > arr[largest]) {
        largest = right;
    }
    
    if (largest != i) {
        int temp = arr[i];
        arr[i] = arr[largest];
        arr[largest] = temp;
        
        heapify(arr, n, largest);
    }
}

// Example:
// Input:  [4, 10, 3, 5, 1]
// Output: [1, 3, 4, 5, 10]
```

---

# Common Problems

## Problem 1: Kth Largest Element

```java
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    
    for (int num : nums) {
        minHeap.offer(num);
        
        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }
    
    return minHeap.peek();
}

// Example: [3,2,1,5,6,4], k=2
// Output: 5 (2nd largest)
// Keep min heap of size k, top is kth largest
```

## Problem 2: Top K Frequent Elements

```java
public int[] topKFrequent(int[] nums, int k) {
    // Count frequency
    Map<Integer, Integer> map = new HashMap<>();
    for (int num : nums) {
        map.put(num, map.getOrDefault(num, 0) + 1);
    }
    
    // Min heap based on frequency
    PriorityQueue<Integer> heap = new PriorityQueue<>(
        (a, b) -> map.get(a) - map.get(b)
    );
    
    for (int num : map.keySet()) {
        heap.offer(num);
        if (heap.size() > k) {
            heap.poll();
        }
    }
    
    int[] result = new int[k];
    for (int i = 0; i < k; i++) {
        result[i] = heap.poll();
    }
    
    return result;
}

// Example: [1,1,1,2,2,3], k=2
// Output: [1,2]
```

## Problem 3: Merge K Sorted Lists

```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> heap = new PriorityQueue<>(
        (a, b) -> a.val - b.val
    );
    
    // Add first node of each list
    for (ListNode list : lists) {
        if (list != null) {
            heap.offer(list);
        }
    }
    
    ListNode dummy = new ListNode(0);
    ListNode current = dummy;
    
    while (!heap.isEmpty()) {
        ListNode node = heap.poll();
        current.next = node;
        current = current.next;
        
        if (node.next != null) {
            heap.offer(node.next);
        }
    }
    
    return dummy.next;
}

// Lists:
// 1 → 4 → 5
// 1 → 3 → 4
// 2 → 6
// Output: 1 → 1 → 2 → 3 → 4 → 4 → 5 → 6
```

## Problem 4: Find Median from Data Stream

```java
class MedianFinder {
    private PriorityQueue<Integer> maxHeap;  // Lower half
    private PriorityQueue<Integer> minHeap;  // Upper half
    
    public MedianFinder() {
        maxHeap = new PriorityQueue<>(Collections.reverseOrder());
        minHeap = new PriorityQueue<>();
    }
    
    public void addNum(int num) {
        if (maxHeap.isEmpty() || num <= maxHeap.peek()) {
            maxHeap.offer(num);
        } else {
            minHeap.offer(num);
        }
        
        // Balance heaps
        if (maxHeap.size() > minHeap.size() + 1) {
            minHeap.offer(maxHeap.poll());
        } else if (minHeap.size() > maxHeap.size()) {
            maxHeap.offer(minHeap.poll());
        }
    }
    
    public double findMedian() {
        if (maxHeap.size() == minHeap.size()) {
            return (maxHeap.peek() + minHeap.peek()) / 2.0;
        }
        return maxHeap.peek();
    }
}

// Stream: 1, 2, 3
// After 1: median = 1
// After 2: median = 1.5
// After 3: median = 2
```

## Problem 5: Kth Smallest in Matrix

```java
public int kthSmallest(int[][] matrix, int k) {
    PriorityQueue<int[]> heap = new PriorityQueue<>(
        (a, b) -> a[0] - b[0]
    );
    
    int n = matrix.length;
    
    // Add first element of each row
    for (int i = 0; i < Math.min(n, k); i++) {
        heap.offer(new int[]{matrix[i][0], i, 0});
    }
    
    int result = 0;
    while (k-- > 0) {
        int[] current = heap.poll();
        result = current[0];
        int row = current[1];
        int col = current[2];
        
        if (col + 1 < n) {
            heap.offer(new int[]{matrix[row][col + 1], row, col + 1});
        }
    }
    
    return result;
}

// Matrix:
// [1,  5,  9]
// [10, 11, 13]
// [12, 13, 15]
// k=8
// Output: 13
```

## Problem 6: Task Scheduler

```java
public int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char task : tasks) {
        freq[task - 'A']++;
    }
    
    PriorityQueue<Integer> heap = new PriorityQueue<>(Collections.reverseOrder());
    for (int f : freq) {
        if (f > 0) heap.offer(f);
    }
    
    int time = 0;
    
    while (!heap.isEmpty()) {
        List<Integer> temp = new ArrayList<>();
        
        for (int i = 0; i <= n; i++) {
            if (!heap.isEmpty()) {
                int count = heap.poll();
                if (count > 1) {
                    temp.add(count - 1);
                }
            }
            time++;
            
            if (heap.isEmpty() && temp.isEmpty()) {
                break;
            }
        }
        
        for (int count : temp) {
            heap.offer(count);
        }
    }
    
    return time;
}

// tasks = ["A","A","A","B","B","B"], n = 2
// A → B → idle → A → B → idle → A → B
// Output: 8
```

---

# Applications

## 1. Priority Queue

```java
// Java PriorityQueue uses Min Heap by default
PriorityQueue<Integer> pq = new PriorityQueue<>();

pq.offer(5);
pq.offer(2);
pq.offer(8);

System.out.println(pq.poll());  // 2 (minimum)

// Max Heap
PriorityQueue<Integer> maxPQ = new PriorityQueue<>(Collections.reverseOrder());
maxPQ.offer(5);
maxPQ.offer(2);
maxPQ.offer(8);

System.out.println(maxPQ.poll());  // 8 (maximum)

// Custom comparator
PriorityQueue<Task> tasks = new PriorityQueue<>(
    (a, b) -> a.priority - b.priority
);
```

## 2. Dijkstra's Algorithm

```java
public int[] shortestPath(List<List<int[]>> graph, int start) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    int[] dist = new int[graph.size()];
    Arrays.fill(dist, Integer.MAX_VALUE);
    
    dist[start] = 0;
    pq.offer(new int[]{start, 0});
    
    while (!pq.isEmpty()) {
        int[] current = pq.poll();
        int node = current[0];
        int distance = current[1];
        
        if (distance > dist[node]) continue;
        
        for (int[] neighbor : graph.get(node)) {
            int next = neighbor[0];
            int weight = neighbor[1];
            int newDist = dist[node] + weight;
            
            if (newDist < dist[next]) {
                dist[next] = newDist;
                pq.offer(new int[]{next, newDist});
            }
        }
    }
    
    return dist;
}
```

## 3. Event Scheduling

```java
class Event {
    String name;
    int time;
    
    public Event(String name, int time) {
        this.name = name;
        this.time = time;
    }
}

class EventScheduler {
    private PriorityQueue<Event> events;
    
    public EventScheduler() {
        events = new PriorityQueue<>((a, b) -> a.time - b.time);
    }
    
    public void scheduleEvent(String name, int time) {
        events.offer(new Event(name, time));
    }
    
    public Event getNextEvent() {
        return events.poll();
    }
}
```

---

## Java PriorityQueue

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
class Task implements Comparable<Task> {
    String name;
    int priority;
    
    @Override
    public int compareTo(Task other) {
        return this.priority - other.priority;
    }
}

PriorityQueue<Task> tasks = new PriorityQueue<>();

// Or use comparator
PriorityQueue<Task> tasks2 = new PriorityQueue<>(
    (a, b) -> b.priority - a.priority
);
```

---

## Time Complexity Summary

| Operation | Time Complexity |
|-----------|----------------|
| Insert | O(log n) |
| Extract Min/Max | O(log n) |
| Peek | O(1) |
| Build Heap | O(n) |
| Heap Sort | O(n log n) |
| Search | O(n) |

---

## Quick Reference

```java
// Min Heap
MinHeap heap = new MinHeap(10);
heap.insert(10);
int min = heap.extractMin();
int peek = heap.peek();

// Java PriorityQueue
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(10);
pq.poll();      // Remove and return min
pq.peek();      // View min

// Max Heap
PriorityQueue<Integer> maxPQ = 
    new PriorityQueue<>(Collections.reverseOrder());

// Heap Sort
heapSort(arr);  // O(n log n)
```

---

**Key Takeaways:**
- 🎯 **Complete binary tree** - filled left to right
- 🎯 **O(log n)** insert and extract
- 🎯 **O(1)** peek min/max
- 🎯 **O(n)** build heap from array
- 🎯 Used for **priority queues**, **heap sort**, **top K problems**
- 🎯 Perfect for **finding min/max efficiently**
