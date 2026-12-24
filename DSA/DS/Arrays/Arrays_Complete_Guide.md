# Arrays in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is an Array?](#what-is-an-array)
2. [Array Basics](#array-basics)
3. [Array Operations](#array-operations)
4. [Common Problems](#common-problems)
5. [2D Arrays](#2d-arrays)
6. [Best Practices](#best-practices)

---

# What is an Array?

An **array** is a container that holds a **fixed number** of elements of the **same type**.

**Visual Representation:**
```
Array: numbers
┌───┬───┬───┬───┬───┐
│ 5 │ 2 │ 8 │ 1 │ 9 │  ← Elements (values)
└───┴───┴───┴───┴───┘
  0   1   2   3   4     ← Indexes (positions)
```

**Key Points:**
- ✅ Fixed size (cannot grow or shrink)
- ✅ Same data type for all elements
- ✅ Fast access by index (O(1))
- ✅ Contiguous memory location
- ❌ Cannot change size after creation

---

# Array Basics

## 1. Declaration & Initialization

```java
// Method 1: Declare then create
int[] numbers;              // Declaration
numbers = new int[5];       // Create array of size 5

// Method 2: Declare and create together
int[] numbers = new int[5];

// Method 3: Declare and initialize with values
int[] numbers = {5, 2, 8, 1, 9};

// Method 4: Using new with values
int[] numbers = new int[]{5, 2, 8, 1, 9};

// Different data types
String[] names = {"Alice", "Bob", "Carol"};
double[] prices = {10.5, 20.3, 15.8};
boolean[] flags = {true, false, true};
```

**Default Values:**
```java
int[] nums = new int[3];      // [0, 0, 0]
String[] words = new String[3]; // [null, null, null]
boolean[] bools = new boolean[3]; // [false, false, false]
```

## 2. Accessing Elements

```java
int[] numbers = {10, 20, 30, 40, 50};

// Read element
int first = numbers[0];     // 10
int third = numbers[2];     // 30
int last = numbers[numbers.length - 1]; // 50

// Modify element
numbers[1] = 25;           // Change 20 to 25
// Result: {10, 25, 30, 40, 50}

// Get array length
int size = numbers.length; // 5
```

## 3. Iterating Through Array

```java
int[] numbers = {5, 2, 8, 1, 9};

// Method 1: For loop
for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}

// Method 2: Enhanced for loop (for-each)
for (int num : numbers) {
    System.out.println(num);
}

// Method 3: While loop
int i = 0;
while (i < numbers.length) {
    System.out.println(numbers[i]);
    i++;
}
```

---

# Array Operations

## 1. Finding Elements

```java
public class ArrayOperations {
    // Find maximum element
    public static int findMax(int[] arr) {
        int max = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }
        return max;
    }
    
    // Find minimum element
    public static int findMin(int[] arr) {
        int min = arr[0];
        for (int num : arr) {
            if (num < min) {
                min = num;
            }
        }
        return min;
    }
    
    // Search for element (Linear Search)
    public static int search(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;  // Return index
            }
        }
        return -1;  // Not found
    }
    
    public static void main(String[] args) {
        int[] numbers = {5, 2, 8, 1, 9};
        System.out.println("Max: " + findMax(numbers));     // 9
        System.out.println("Min: " + findMin(numbers));     // 1
        System.out.println("Index of 8: " + search(numbers, 8)); // 2
    }
}
```

## 2. Reversing Array

```java
public static void reverseArray(int[] arr) {
    int left = 0;
    int right = arr.length - 1;
    
    while (left < right) {
        // Swap elements
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        
        left++;
        right--;
    }
}

// Visual:
// Before: [5, 2, 8, 1, 9]
//          ↑           ↑
//        left        right

// After:  [9, 1, 8, 2, 5]
```

## 3. Copying Array

```java
int[] original = {1, 2, 3, 4, 5};

// Method 1: Loop (manual copy)
int[] copy1 = new int[original.length];
for (int i = 0; i < original.length; i++) {
    copy1[i] = original[i];
}

// Method 2: Arrays.copyOf()
int[] copy2 = Arrays.copyOf(original, original.length);

// Method 3: System.arraycopy()
int[] copy3 = new int[original.length];
System.arraycopy(original, 0, copy3, 0, original.length);

// Method 4: clone()
int[] copy4 = original.clone();
```

## 4. Sorting Array

```java
import java.util.Arrays;

int[] numbers = {5, 2, 8, 1, 9};

// Sort in ascending order
Arrays.sort(numbers);
System.out.println(Arrays.toString(numbers)); // [1, 2, 5, 8, 9]

// Sort in descending order (for Integer array)
Integer[] nums = {5, 2, 8, 1, 9};
Arrays.sort(nums, Collections.reverseOrder());
System.out.println(Arrays.toString(nums)); // [9, 8, 5, 2, 1]
```

## 5. Comparing Arrays

```java
int[] arr1 = {1, 2, 3};
int[] arr2 = {1, 2, 3};

// Wrong way
System.out.println(arr1 == arr2);  // false (compares references)

// Correct way
System.out.println(Arrays.equals(arr1, arr2));  // true (compares values)
```

## 6. Filling Array

```java
int[] numbers = new int[5];

// Fill entire array with value
Arrays.fill(numbers, 10);
System.out.println(Arrays.toString(numbers)); // [10, 10, 10, 10, 10]

// Fill specific range
Arrays.fill(numbers, 1, 4, 20);  // Fill index 1 to 3
System.out.println(Arrays.toString(numbers)); // [10, 20, 20, 20, 10]
```

---

# Common Problems

## Problem 1: Find Second Largest

```java
public static int findSecondLargest(int[] arr) {
    if (arr.length < 2) return -1;
    
    int largest = Integer.MIN_VALUE;
    int secondLargest = Integer.MIN_VALUE;
    
    for (int num : arr) {
        if (num > largest) {
            secondLargest = largest;
            largest = num;
        } else if (num > secondLargest && num != largest) {
            secondLargest = num;
        }
    }
    
    return secondLargest;
}

// Example: [5, 2, 8, 1, 9] → Second largest = 8
```

## Problem 2: Remove Duplicates (Sorted Array)

```java
public static int removeDuplicates(int[] arr) {
    if (arr.length == 0) return 0;
    
    int unique = 0;  // Index for unique elements
    
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] != arr[unique]) {
            unique++;
            arr[unique] = arr[i];
        }
    }
    
    return unique + 1;  // Count of unique elements
}

// Visual:
// Input:  [1, 1, 2, 2, 3, 4, 4]
// Output: [1, 2, 3, 4, _, _, _]
// Return: 4 (number of unique elements)
```

## Problem 3: Rotate Array

```java
// Rotate array to the right by k steps
public static void rotateArray(int[] arr, int k) {
    k = k % arr.length;  // Handle k > length
    
    // Reverse entire array
    reverse(arr, 0, arr.length - 1);
    // Reverse first k elements
    reverse(arr, 0, k - 1);
    // Reverse remaining elements
    reverse(arr, k, arr.length - 1);
}

private static void reverse(int[] arr, int start, int end) {
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}

// Example: [1, 2, 3, 4, 5], k=2 → [4, 5, 1, 2, 3]
```

## Problem 4: Move Zeros to End

```java
public static void moveZerosToEnd(int[] arr) {
    int nonZeroIndex = 0;
    
    // Move all non-zero elements to front
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] != 0) {
            arr[nonZeroIndex] = arr[i];
            nonZeroIndex++;
        }
    }
    
    // Fill remaining with zeros
    while (nonZeroIndex < arr.length) {
        arr[nonZeroIndex] = 0;
        nonZeroIndex++;
    }
}

// Example: [0, 1, 0, 3, 12] → [1, 3, 12, 0, 0]
```

## Problem 5: Find Missing Number

```java
// Array contains numbers 1 to n, one is missing
public static int findMissingNumber(int[] arr, int n) {
    int expectedSum = n * (n + 1) / 2;
    int actualSum = 0;
    
    for (int num : arr) {
        actualSum += num;
    }
    
    return expectedSum - actualSum;
}

// Example: [1, 2, 4, 5], n=5 → Missing = 3
```

## Problem 6: Two Sum Problem

```java
import java.util.*;

public static int[] twoSum(int[] arr, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    
    for (int i = 0; i < arr.length; i++) {
        int complement = target - arr[i];
        
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        
        map.put(arr[i], i);
    }
    
    return new int[]{};
}

// Example: [2, 7, 11, 15], target=9 → [0, 1] (2 + 7 = 9)
```

---

# 2D Arrays

## Basics

```java
// Declaration and initialization
int[][] matrix = new int[3][4];  // 3 rows, 4 columns

// Initialize with values
int[][] matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12}
};

// Visual:
// matrix[row][column]
//     ┌──────┬──────┬──────┬──────┐
//     │  1   │  2   │  3   │  4   │  Row 0
//     ├──────┼──────┼──────┼──────┤
//     │  5   │  6   │  7   │  8   │  Row 1
//     ├──────┼──────┼──────┼──────┤
//     │  9   │  10  │  11  │  12  │  Row 2
//     └──────┴──────┴──────┴──────┘
//      Col 0  Col 1  Col 2  Col 3

// Access elements
int value = matrix[1][2];  // 7 (row 1, column 2)

// Get dimensions
int rows = matrix.length;        // 3
int cols = matrix[0].length;     // 4
```

## Iterating 2D Array

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

// Method 1: Nested for loop
for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        System.out.print(matrix[i][j] + " ");
    }
    System.out.println();
}

// Method 2: Enhanced for loop
for (int[] row : matrix) {
    for (int value : row) {
        System.out.print(value + " ");
    }
    System.out.println();
}
```

## 2D Array Problems

```java
// Problem 1: Find sum of all elements
public static int sumMatrix(int[][] matrix) {
    int sum = 0;
    for (int[] row : matrix) {
        for (int value : row) {
            sum += value;
        }
    }
    return sum;
}

// Problem 2: Transpose matrix
public static int[][] transpose(int[][] matrix) {
    int rows = matrix.length;
    int cols = matrix[0].length;
    int[][] result = new int[cols][rows];
    
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            result[j][i] = matrix[i][j];
        }
    }
    
    return result;
}

// Visual:
// Original:        Transpose:
// [1, 2, 3]        [1, 4]
// [4, 5, 6]   →    [2, 5]
//                  [3, 6]

// Problem 3: Print diagonal elements
public static void printDiagonals(int[][] matrix) {
    // Main diagonal (top-left to bottom-right)
    System.out.print("Main diagonal: ");
    for (int i = 0; i < matrix.length; i++) {
        System.out.print(matrix[i][i] + " ");
    }
    System.out.println();
    
    // Anti-diagonal (top-right to bottom-left)
    System.out.print("Anti-diagonal: ");
    int n = matrix.length;
    for (int i = 0; i < n; i++) {
        System.out.print(matrix[i][n - 1 - i] + " ");
    }
}

// Visual:
// [1, 2, 3]
// [4, 5, 6]
// [7, 8, 9]
// Main diagonal: 1, 5, 9
// Anti-diagonal: 3, 5, 7
```

---

# Best Practices

## ✅ Do's

```java
// 1. Check array bounds before accessing
if (index >= 0 && index < arr.length) {
    int value = arr[index];
}

// 2. Use enhanced for loop when you don't need index
for (int num : numbers) {
    System.out.println(num);
}

// 3. Use Arrays utility class
Arrays.sort(arr);
Arrays.toString(arr);
Arrays.equals(arr1, arr2);

// 4. Initialize with meaningful values
int[] scores = {85, 90, 78, 92};  // Clear and readable

// 5. Use meaningful variable names
int[] studentScores = new int[30];  // Good
int[] arr = new int[30];            // Not descriptive
```

## ❌ Don'ts

```java
// 1. Don't access without bounds checking
int value = arr[100];  // May cause ArrayIndexOutOfBoundsException

// 2. Don't compare arrays with ==
if (arr1 == arr2) { }  // Wrong - compares references
// Use: Arrays.equals(arr1, arr2)

// 3. Don't modify array while iterating
for (int i = 0; i < arr.length; i++) {
    arr = new int[10];  // Don't do this!
}

// 4. Don't forget array is fixed size
int[] arr = new int[5];
// Can't add 6th element!

// 5. Don't use magic numbers
int[] arr = new int[100];  // What is 100?
// Use: final int MAX_STUDENTS = 100;
```

## Time Complexity Reference

| Operation | Time Complexity |
|-----------|----------------|
| Access by index | O(1) |
| Search (unsorted) | O(n) |
| Search (sorted) | O(log n) with binary search |
| Insert at end | O(1) |
| Insert at beginning | O(n) |
| Delete | O(n) |
| Sort | O(n log n) |

---

## Common Use Cases

**When to use Arrays:**
- ✅ Fixed size collection
- ✅ Fast access by index needed
- ✅ Memory-efficient storage
- ✅ Primitive data types
- ✅ When size is known in advance

**When NOT to use Arrays:**
- ❌ Need dynamic size (use ArrayList)
- ❌ Frequent insertions/deletions in middle
- ❌ Need additional functionality (sorting, searching)
- ❌ Complex data operations (use Collections)

---

## Quick Reference

```java
// Create
int[] arr = {1, 2, 3, 4, 5};
int[] arr = new int[10];

// Access
int value = arr[0];
arr[0] = 10;

// Length
int len = arr.length;

// Loop
for (int i = 0; i < arr.length; i++) { }
for (int num : arr) { }

// Utility methods
Arrays.sort(arr);
Arrays.toString(arr);
Arrays.copyOf(arr, length);
Arrays.fill(arr, value);
Arrays.equals(arr1, arr2);

// 2D Array
int[][] matrix = new int[3][4];
int value = matrix[row][col];
```

---

**Key Takeaways:**
- 🎯 Arrays have **fixed size** - cannot grow or shrink
- 🎯 Access by index is **super fast** - O(1)
- 🎯 All elements must be **same type**
- 🎯 Use **Arrays** utility class for common operations
- 🎯 Check **bounds** before accessing elements
- 🎯 For dynamic size, use **ArrayList** instead
