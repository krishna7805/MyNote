# Hash Table in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Hash Table?](#what-is-a-hash-table)
2. [Hash Functions](#hash-functions)
3. [Collision Handling](#collision-handling)
4. [Implementation](#implementation)
5. [Common Problems](#common-problems)
6. [Applications](#applications)

---

# What is a Hash Table?

A **Hash Table** (HashMap) is a data structure that maps **keys** to **values** using a **hash function**.

**Visual Representation:**
```
Key → Hash Function → Index → Value

"apple"  → hash() → 3 → "fruit"
"car"    → hash() → 7 → "vehicle"
"java"   → hash() → 2 → "language"

Hash Table:
┌───┬────────────┐
│ 0 │            │
├───┼────────────┤
│ 1 │            │
├───┼────────────┤
│ 2 │ java→lang  │
├───┼────────────┤
│ 3 │ apple→fruit│
├───┼────────────┤
│ 4 │            │
├───┼────────────┤
│ 5 │            │
├───┼────────────┤
│ 6 │            │
├───┼────────────┤
│ 7 │ car→vehicle│
└───┴────────────┘
```

**Key Features:**
- ✅ Average O(1) insert, search, delete
- ✅ Stores key-value pairs
- ✅ No ordering of keys
- ✅ Keys must be unique
- ❌ Requires more memory

---

# Hash Functions

A good hash function:
- Distributes keys uniformly
- Fast to compute
- Deterministic (same input → same output)

```java
// Simple hash function
public int hash(String key, int tableSize) {
    int hash = 0;
    for (char c : key.toCharArray()) {
        hash = (hash * 31 + c) % tableSize;
    }
    return Math.abs(hash);
}

// Java's hashCode()
String key = "apple";
int hashCode = key.hashCode();
int index = Math.abs(hashCode % tableSize);

// For integers
public int hash(int key, int tableSize) {
    return key % tableSize;
}
```

**Load Factor:**
```
Load Factor = Number of entries / Table size

If load factor > threshold (usually 0.75):
→ Resize table (rehashing)
→ Create larger table
→ Rehash all entries
```

---

# Collision Handling

When two keys hash to same index:

## 1. Chaining (Separate Chaining)

```
Each bucket contains a linked list

Index 0: → ["cat", "pet"] → ["dog", "pet"] → null
Index 1: → null
Index 2: → ["bird", "animal"] → null
Index 3: → ["fish", "pet"] → ["lion", "wild"] → null

Visual:
┌───┬──────────────────────────┐
│ 0 │ cat→pet → dog→pet        │
├───┼──────────────────────────┤
│ 1 │ null                     │
├───┼──────────────────────────┤
│ 2 │ bird→animal              │
├───┼──────────────────────────┤
│ 3 │ fish→pet → lion→wild     │
└───┴──────────────────────────┘
```

## 2. Open Addressing

**Linear Probing:**
```
If index i is occupied, try i+1, i+2, i+3...

Insert "cat" at index 2:
┌───┬─────┐
│ 0 │     │
├───┼─────┤
│ 1 │     │
├───┼─────┤
│ 2 │ cat │  ← Inserted here
├───┼─────┤
│ 3 │     │
└───┴─────┘

Insert "dog" (also hashes to 2):
┌───┬─────┐
│ 0 │     │
├───┼─────┤
│ 1 │     │
├───┼─────┤
│ 2 │ cat │  ← Occupied
├───┼─────┤
│ 3 │ dog │  ← Insert at next available
└───┴─────┘
```

**Quadratic Probing:**
```
Try i+1², i+2², i+3²...
Reduces clustering
```

**Double Hashing:**
```
Use second hash function for step size
index = (hash1(key) + i * hash2(key)) % size
```

---

# Implementation

## Hash Table with Chaining

```java
class HashNode<K, V> {
    K key;
    V value;
    HashNode<K, V> next;
    
    public HashNode(K key, V value) {
        this.key = key;
        this.value = value;
        this.next = null;
    }
}

class HashTable<K, V> {
    private HashNode<K, V>[] buckets;
    private int capacity;
    private int size;
    
    @SuppressWarnings("unchecked")
    public HashTable(int capacity) {
        this.capacity = capacity;
        buckets = new HashNode[capacity];
        size = 0;
    }
    
    // Hash function
    private int getBucketIndex(K key) {
        int hashCode = key.hashCode();
        return Math.abs(hashCode % capacity);
    }
    
    // Put - O(1) average
    public void put(K key, V value) {
        int index = getBucketIndex(key);
        HashNode<K, V> head = buckets[index];
        
        // Check if key exists
        while (head != null) {
            if (head.key.equals(key)) {
                head.value = value;  // Update value
                return;
            }
            head = head.next;
        }
        
        // Insert at beginning
        head = buckets[index];
        HashNode<K, V> newNode = new HashNode<>(key, value);
        newNode.next = head;
        buckets[index] = newNode;
        size++;
        
        // Check load factor
        if ((1.0 * size) / capacity >= 0.75) {
            resize();
        }
    }
    
    // Get - O(1) average
    public V get(K key) {
        int index = getBucketIndex(key);
        HashNode<K, V> head = buckets[index];
        
        while (head != null) {
            if (head.key.equals(key)) {
                return head.value;
            }
            head = head.next;
        }
        
        return null;  // Not found
    }
    
    // Remove - O(1) average
    public V remove(K key) {
        int index = getBucketIndex(key);
        HashNode<K, V> head = buckets[index];
        HashNode<K, V> prev = null;
        
        while (head != null) {
            if (head.key.equals(key)) {
                if (prev != null) {
                    prev.next = head.next;
                } else {
                    buckets[index] = head.next;
                }
                size--;
                return head.value;
            }
            prev = head;
            head = head.next;
        }
        
        return null;
    }
    
    // Contains key - O(1) average
    public boolean containsKey(K key) {
        return get(key) != null;
    }
    
    // Size - O(1)
    public int size() {
        return size;
    }
    
    // Is empty - O(1)
    public boolean isEmpty() {
        return size == 0;
    }
    
    // Resize - O(n)
    @SuppressWarnings("unchecked")
    private void resize() {
        HashNode<K, V>[] oldBuckets = buckets;
        capacity *= 2;
        buckets = new HashNode[capacity];
        size = 0;
        
        // Rehash all entries
        for (HashNode<K, V> head : oldBuckets) {
            while (head != null) {
                put(head.key, head.value);
                head = head.next;
            }
        }
    }
    
    // Display
    public void display() {
        for (int i = 0; i < capacity; i++) {
            System.out.print("Bucket " + i + ": ");
            HashNode<K, V> head = buckets[i];
            while (head != null) {
                System.out.print("[" + head.key + "=" + head.value + "] ");
                head = head.next;
            }
            System.out.println();
        }
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        HashTable<String, Integer> map = new HashTable<>(5);
        
        map.put("apple", 10);
        map.put("banana", 20);
        map.put("orange", 30);
        
        System.out.println("apple: " + map.get("apple"));    // 10
        System.out.println("banana: " + map.get("banana"));  // 20
        
        map.remove("banana");
        System.out.println("Size: " + map.size());  // 2
        
        map.display();
    }
}
```

## Hash Table with Linear Probing

```java
class HashTableLinearProbing<K, V> {
    private K[] keys;
    private V[] values;
    private int capacity;
    private int size;
    
    @SuppressWarnings("unchecked")
    public HashTableLinearProbing(int capacity) {
        this.capacity = capacity;
        keys = (K[]) new Object[capacity];
        values = (V[]) new Object[capacity];
        size = 0;
    }
    
    private int hash(K key) {
        return Math.abs(key.hashCode() % capacity);
    }
    
    public void put(K key, V value) {
        int index = hash(key);
        
        // Linear probing
        while (keys[index] != null) {
            if (keys[index].equals(key)) {
                values[index] = value;  // Update
                return;
            }
            index = (index + 1) % capacity;  // Next slot
        }
        
        keys[index] = key;
        values[index] = value;
        size++;
    }
    
    public V get(K key) {
        int index = hash(key);
        
        while (keys[index] != null) {
            if (keys[index].equals(key)) {
                return values[index];
            }
            index = (index + 1) % capacity;
        }
        
        return null;
    }
    
    public void remove(K key) {
        int index = hash(key);
        
        while (keys[index] != null) {
            if (keys[index].equals(key)) {
                keys[index] = null;
                values[index] = null;
                size--;
                
                // Rehash subsequent entries
                rehashCluster(index);
                return;
            }
            index = (index + 1) % capacity;
        }
    }
    
    private void rehashCluster(int index) {
        index = (index + 1) % capacity;
        
        while (keys[index] != null) {
            K tempKey = keys[index];
            V tempValue = values[index];
            
            keys[index] = null;
            values[index] = null;
            size--;
            
            put(tempKey, tempValue);
            index = (index + 1) % capacity;
        }
    }
}
```

---

# Common Problems

## Problem 1: Two Sum

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        
        map.put(nums[i], i);
    }
    
    return new int[]{};
}

// Example: nums=[2,7,11,15], target=9
// Output: [0,1] (2+7=9)
```

## Problem 2: Group Anagrams

```java
public List<List<String>> groupAnagrams(String[] words) {
    Map<String, List<String>> map = new HashMap<>();
    
    for (String word : words) {
        char[] chars = word.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars);
        
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
    }
    
    return new ArrayList<>(map.values());
}

// Input: ["eat","tea","tan","ate","nat","bat"]
// Output: [["eat","tea","ate"],["tan","nat"],["bat"]]
```

## Problem 3: First Non-Repeating Character

```java
public int firstUniqChar(String s) {
    Map<Character, Integer> map = new HashMap<>();
    
    // Count frequency
    for (char c : s.toCharArray()) {
        map.put(c, map.getOrDefault(c, 0) + 1);
    }
    
    // Find first with count 1
    for (int i = 0; i < s.length(); i++) {
        if (map.get(s.charAt(i)) == 1) {
            return i;
        }
    }
    
    return -1;
}

// Input: "leetcode"
// Output: 0 (first 'l')
```

## Problem 4: Longest Substring Without Repeating

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> map = new HashMap<>();
    int maxLength = 0;
    int start = 0;
    
    for (int end = 0; end < s.length(); end++) {
        char c = s.charAt(end);
        
        if (map.containsKey(c)) {
            start = Math.max(start, map.get(c) + 1);
        }
        
        map.put(c, end);
        maxLength = Math.max(maxLength, end - start + 1);
    }
    
    return maxLength;
}

// Input: "abcabcbb"
// Output: 3 ("abc")
```

## Problem 5: Subarray Sum Equals K

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> map = new HashMap<>();
    map.put(0, 1);
    
    int count = 0;
    int sum = 0;
    
    for (int num : nums) {
        sum += num;
        
        if (map.containsKey(sum - k)) {
            count += map.get(sum - k);
        }
        
        map.put(sum, map.getOrDefault(sum, 0) + 1);
    }
    
    return count;
}

// Input: nums=[1,1,1], k=2
// Output: 2 ([1,1] twice)
```

## Problem 6: Valid Anagram

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    
    Map<Character, Integer> map = new HashMap<>();
    
    for (char c : s.toCharArray()) {
        map.put(c, map.getOrDefault(c, 0) + 1);
    }
    
    for (char c : t.toCharArray()) {
        if (!map.containsKey(c) || map.get(c) == 0) {
            return false;
        }
        map.put(c, map.get(c) - 1);
    }
    
    return true;
}

// Alternative: Using array for lowercase letters
public boolean isAnagram2(String s, String t) {
    if (s.length() != t.length()) return false;
    
    int[] count = new int[26];
    
    for (char c : s.toCharArray()) {
        count[c - 'a']++;
    }
    
    for (char c : t.toCharArray()) {
        count[c - 'a']--;
        if (count[c - 'a'] < 0) return false;
    }
    
    return true;
}
```

## Problem 7: LRU Cache

```java
class LRUCache {
    private Map<Integer, Node> map;
    private int capacity;
    private Node head, tail;
    
    class Node {
        int key, value;
        Node prev, next;
        
        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        map = new HashMap<>();
        
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head.next = tail;
        tail.prev = head;
    }
    
    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        
        Node node = map.get(key);
        remove(node);
        addToFront(node);
        return node.value;
    }
    
    public void put(int key, int value) {
        if (map.containsKey(key)) {
            remove(map.get(key));
        }
        
        Node node = new Node(key, value);
        map.put(key, node);
        addToFront(node);
        
        if (map.size() > capacity) {
            Node toRemove = tail.prev;
            remove(toRemove);
            map.remove(toRemove.key);
        }
    }
    
    private void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    private void addToFront(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

---

# Applications

## 1. Caching

```java
class Cache<K, V> {
    private Map<K, V> cache = new HashMap<>();
    
    public V get(K key) {
        return cache.get(key);
    }
    
    public void put(K key, V value) {
        cache.put(key, value);
    }
    
    public void clear() {
        cache.clear();
    }
}
```

## 2. Frequency Counter

```java
public Map<String, Integer> wordFrequency(String[] words) {
    Map<String, Integer> freq = new HashMap<>();
    
    for (String word : words) {
        freq.put(word, freq.getOrDefault(word, 0) + 1);
    }
    
    return freq;
}
```

## 3. Database Indexing

```java
class Database {
    private Map<Integer, Record> records = new HashMap<>();
    
    public void insert(int id, Record record) {
        records.put(id, record);
    }
    
    public Record find(int id) {
        return records.get(id);
    }
    
    public void delete(int id) {
        records.remove(id);
    }
}
```

---

## Java HashMap

```java
import java.util.HashMap;
import java.util.Map;

// Create
Map<String, Integer> map = new HashMap<>();

// Put
map.put("apple", 10);
map.put("banana", 20);

// Get
int value = map.get("apple");  // 10
int defaultValue = map.getOrDefault("grape", 0);  // 0

// Remove
map.remove("banana");

// Contains
boolean hasKey = map.containsKey("apple");
boolean hasValue = map.containsValue(10);

// Size
int size = map.size();
boolean empty = map.isEmpty();

// Iterate
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}

for (String key : map.keySet()) {
    System.out.println(key);
}

for (Integer value : map.values()) {
    System.out.println(value);
}

// Java 8+
map.forEach((key, value) -> System.out.println(key + ": " + value));

// Compute methods
map.computeIfAbsent("key", k -> 0);
map.computeIfPresent("key", (k, v) -> v + 1);
map.merge("key", 1, Integer::sum);
```

---

## Time Complexity Summary

| Operation | Average | Worst Case |
|-----------|---------|------------|
| Insert    |   O(1)  |   O(n)     |
| Search    |   O(1)  |    O(n)    |
| Delete    |   O(1)  |    O(n)    |
| Space     |  O(n)   |    O(n)    |

---

## Quick Reference

```java
// Custom Hash Table
HashTable<String, Integer> table = new HashTable<>(10);
table.put("key", 100);
int value = table.get("key");
table.remove("key");

// Java HashMap
Map<String, Integer> map = new HashMap<>();
map.put("key", 100);
map.get("key");
map.remove("key");
map.containsKey("key");
map.getOrDefault("key", 0);

// Common patterns
// Frequency map
map.put(key, map.getOrDefault(key, 0) + 1);

// Group items
map.computeIfAbsent(key, k -> new ArrayList<>()).add(item);

// Update value
map.merge(key, 1, Integer::sum);
```

---

**Key Takeaways:**
- 🎯 **O(1)** average insert, search, delete
- 🎯 **Hash function** converts key to index
- 🎯 **Collision handling** - chaining or open addressing
- 🎯 **Load factor** triggers resizing
- 🎯 Perfect for **fast lookups**, **caching**, **counting**
- 🎯 Used in **databases**, **compilers**, **spell checkers**