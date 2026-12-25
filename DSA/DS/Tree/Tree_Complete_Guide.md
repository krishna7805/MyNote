# Tree in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Tree?](#what-is-a-tree)
2. [Binary Tree](#binary-tree)
3. [Binary Search Tree](#binary-search-tree)
4. [Tree Traversals](#tree-traversals)
5. [Common Problems](#common-problems)
6. [Applications](#applications)

---

# What is a Tree?

A **Tree** is a hierarchical data structure with nodes connected by edges. No cycles allowed.

**Visual Representation:**
```
         1          ← Root
        /|\
       / | \
      2  3  4       ← Children of 1
     /|     |\
    5 6     7 8      ← Leaf nodes

Tree Terminology:
- Root: Top node (1)
- Parent: Node with children (1, 2, 4)
- Child: Node below parent
- Leaf: Node with no children (3, 5, 6, 7, 8)
- Height: Longest path from root to leaf (3)
- Depth: Distance from root
- Siblings: Nodes with same parent (2, 3, 4)
```

**Key Terms:**
- **Root** - Top node
- **Parent** - Node with children
- **Child** - Node below parent
- **Leaf** - Node with no children
- **Height** - Longest path from root to leaf
- **Depth** - Distance from root to node

---

# Binary Tree

A tree where each node has **at most 2 children** (left and right).

**Visual:**
```
       1
      / \
     2   3
    / \   \
   4   5   6

Properties:
- Max nodes at level L: 2^L
- Max nodes in tree of height H: 2^(H+1) - 1
- Min height for N nodes: log₂(N+1) - 1
```

## Types of Binary Trees

### 1. Full Binary Tree
```
       1
      / \
     2   3
    / \
   4   5

Every node has 0 or 2 children
```

### 2. Complete Binary Tree
```
       1
      / \
     2   3
    / \  /
   4  5 6

All levels filled except last
Last level filled from left
```

### 3. Perfect Binary Tree
```
       1
      / \
     2   3
    / \ / \
   4  5 6  7

All internal nodes have 2 children
All leaves at same level
```

### 4. Balanced Binary Tree
```
       1
      / \
     2   3
    /
   4

Height of left and right subtrees
differ by at most 1
```

## Implementation

```java
class TreeNode {
    int data;
    TreeNode left;
    TreeNode right;
    
    public TreeNode(int data) {
        this.data = data;
        this.left = null;
        this.right = null;
    }
}

class BinaryTree {
    TreeNode root;
    
    public BinaryTree() {
        root = null;
    }
    
    // Insert (level order)
    public void insert(int data) {
        TreeNode newNode = new TreeNode(data);
        
        if (root == null) {
            root = newNode;
            return;
        }
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        
        while (!queue.isEmpty()) {
            TreeNode current = queue.poll();
            
            if (current.left == null) {
                current.left = newNode;
                return;
            } else {
                queue.offer(current.left);
            }
            
            if (current.right == null) {
                current.right = newNode;
                return;
            } else {
                queue.offer(current.right);
            }
        }
    }
    
    // Height of tree
    public int height(TreeNode node) {
        if (node == null) return -1;
        
        int leftHeight = height(node.left);
        int rightHeight = height(node.right);
        
        return Math.max(leftHeight, rightHeight) + 1;
    }
    
    // Count nodes
    public int countNodes(TreeNode node) {
        if (node == null) return 0;
        
        return 1 + countNodes(node.left) + countNodes(node.right);
    }
    
    // Count leaf nodes
    public int countLeafNodes(TreeNode node) {
        if (node == null) return 0;
        if (node.left == null && node.right == null) return 1;
        
        return countLeafNodes(node.left) + countLeafNodes(node.right);
    }
}
```

---

# Binary Search Tree

A Binary Tree where:
- **Left subtree** < Node
- **Right subtree** > Node
- Both subtrees are BST

**Visual:**
```
        50
       /  \
      30   70
     / \   / \
    20 40 60 80

For any node:
- All left descendants < node
- All right descendants > node
```

## BST Implementation

```java
class BST {
    TreeNode root;
    
    // Insert - O(log n) average, O(n) worst
    public TreeNode insert(TreeNode node, int data) {
        if (node == null) {
            return new TreeNode(data);
        }
        
        if (data < node.data) {
            node.left = insert(node.left, data);
        } else if (data > node.data) {
            node.right = insert(node.right, data);
        }
        
        return node;
    }
    
    // Search - O(log n) average, O(n) worst
    public boolean search(TreeNode node, int data) {
        if (node == null) return false;
        
        if (data == node.data) return true;
        
        if (data < node.data) {
            return search(node.left, data);
        } else {
            return search(node.right, data);
        }
    }
    
    // Find minimum
    public TreeNode findMin(TreeNode node) {
        while (node.left != null) {
            node = node.left;
        }
        return node;
    }
    
    // Find maximum
    public TreeNode findMax(TreeNode node) {
        while (node.right != null) {
            node = node.right;
        }
        return node;
    }
    
    // Delete node
    public TreeNode delete(TreeNode node, int data) {
        if (node == null) return null;
        
        if (data < node.data) {
            node.left = delete(node.left, data);
        } else if (data > node.data) {
            node.right = delete(node.right, data);
        } else {
            // Node to delete found
            
            // Case 1: Leaf node
            if (node.left == null && node.right == null) {
                return null;
            }
            
            // Case 2: One child
            if (node.left == null) {
                return node.right;
            }
            if (node.right == null) {
                return node.left;
            }
            
            // Case 3: Two children
            TreeNode successor = findMin(node.right);
            node.data = successor.data;
            node.right = delete(node.right, successor.data);
        }
        
        return node;
    }
}
```

---

# Tree Traversals

## 1. Inorder (Left → Root → Right)

```java
public void inorder(TreeNode node) {
    if (node == null) return;
    
    inorder(node.left);
    System.out.print(node.data + " ");
    inorder(node.right);
}

// Tree:      4
//           / \
//          2   5
//         / \
//        1   3
// Output: 1 2 3 4 5 (Sorted for BST!)
```

## 2. Preorder (Root → Left → Right)

```java
public void preorder(TreeNode node) {
    if (node == null) return;
    
    System.out.print(node.data + " ");
    preorder(node.left);
    preorder(node.right);
}

// Tree:      4
//           / \
//          2   5
//         / \
//        1   3
// Output: 4 2 1 3 5
```

## 3. Postorder (Left → Right → Root)

```java
public void postorder(TreeNode node) {
    if (node == null) return;
    
    postorder(node.left);
    postorder(node.right);
    System.out.print(node.data + " ");
}

// Tree:      4
//           / \
//          2   5
//         / \
//        1   3
// Output: 1 3 2 5 4
```

## 4. Level Order (BFS)

```java
public void levelOrder(TreeNode root) {
    if (root == null) return;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        TreeNode node = queue.poll();
        System.out.print(node.data + " ");
        
        if (node.left != null) queue.offer(node.left);
        if (node.right != null) queue.offer(node.right);
    }
}

// Tree:      4
//           / \
//          2   5
//         / \
//        1   3
// Output: 4 2 5 1 3
```

**Visual Comparison:**
```
        1
       / \
      2   3
     / \
    4   5

Inorder:   4 2 5 1 3
Preorder:  1 2 4 5 3
Postorder: 4 5 2 3 1
Level:     1 2 3 4 5
```

---

# Common Problems

## Problem 1: Maximum Depth

```java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    
    int leftDepth = maxDepth(root.left);
    int rightDepth = maxDepth(root.right);
    
    return Math.max(leftDepth, rightDepth) + 1;
}
```

## Problem 2: Check if Balanced

```java
public boolean isBalanced(TreeNode root) {
    return checkHeight(root) != -1;
}

private int checkHeight(TreeNode node) {
    if (node == null) return 0;
    
    int leftHeight = checkHeight(node.left);
    if (leftHeight == -1) return -1;
    
    int rightHeight = checkHeight(node.right);
    if (rightHeight == -1) return -1;
    
    if (Math.abs(leftHeight - rightHeight) > 1) {
        return -1;
    }
    
    return Math.max(leftHeight, rightHeight) + 1;
}
```

## Problem 3: Lowest Common Ancestor (BST)

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null) return null;
    
    // Both in left subtree
    if (p.data < root.data && q.data < root.data) {
        return lowestCommonAncestor(root.left, p, q);
    }
    
    // Both in right subtree
    if (p.data > root.data && q.data > root.data) {
        return lowestCommonAncestor(root.right, p, q);
    }
    
    // Split point
    return root;
}
```

## Problem 4: Diameter of Tree

```java
int diameter = 0;

public int diameterOfBinaryTree(TreeNode root) {
    height(root);
    return diameter;
}

private int height(TreeNode node) {
    if (node == null) return 0;
    
    int left = height(node.left);
    int right = height(node.right);
    
    diameter = Math.max(diameter, left + right);
    
    return Math.max(left, right) + 1;
}
```

## Problem 5: Validate BST

```java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    
    if (node.data <= min || node.data >= max) {
        return false;
    }
    
    return validate(node.left, min, node.data) &&
           validate(node.right, node.data, max);
}
```

## Problem 6: Path Sum

```java
public boolean hasPathSum(TreeNode root, int targetSum) {
    if (root == null) return false;
    
    // Leaf node
    if (root.left == null && root.right == null) {
        return targetSum == root.data;
    }
    
    return hasPathSum(root.left, targetSum - root.data) ||
           hasPathSum(root.right, targetSum - root.data);
}
```

## Problem 7: Mirror Tree

```java
public TreeNode mirror(TreeNode root) {
    if (root == null) return null;
    
    TreeNode left = mirror(root.left);
    TreeNode right = mirror(root.right);
    
    root.left = right;
    root.right = left;
    
    return root;
}

// Before:    1          After:     1
//           / \                   / \
//          2   3                 3   2
```

## Problem 8: Zigzag Level Order

```java
public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    boolean leftToRight = true;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            
            if (leftToRight) {
                level.add(node.data);
            } else {
                level.add(0, node.data);
            }
            
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        
        result.add(level);
        leftToRight = !leftToRight;
    }
    
    return result;
}

// Tree:       1
//            / \
//           2   3
//          / \ / \
//         4  5 6  7
// Output: [[1], [3,2], [4,5,6,7]]
```

---

# Applications

## 1. Expression Tree

```java
// Represents: ((a+b)*c)
//        *
//       / \
//      +   c
//     / \
//    a   b

public int evaluate(TreeNode root) {
    if (root.left == null && root.right == null) {
        return Integer.parseInt(root.data);
    }
    
    int left = evaluate(root.left);
    int right = evaluate(root.right);
    
    switch (root.data) {
        case "+": return left + right;
        case "-": return left - right;
        case "*": return left * right;
        case "/": return left / right;
    }
    
    return 0;
}
```

## 2. File System

```java
class FileNode {
    String name;
    boolean isDirectory;
    List<FileNode> children;
    
    public FileNode(String name, boolean isDirectory) {
        this.name = name;
        this.isDirectory = isDirectory;
        this.children = new ArrayList<>();
    }
}

// Directory structure:
//     root/
//     ├── documents/
//     │   ├── file1.txt
//     │   └── file2.pdf
//     └── pictures/
//         └── photo.jpg
```

## 3. Autocomplete (Trie)

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isEndOfWord = false;
}

class Trie {
    TrieNode root = new TrieNode();
    
    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int index = c - 'a';
            if (node.children[index] == null) {
                node.children[index] = new TrieNode();
            }
            node = node.children[index];
        }
        node.isEndOfWord = true;
    }
    
    public boolean search(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int index = c - 'a';
            if (node.children[index] == null) {
                return false;
            }
            node = node.children[index];
        }
        return node.isEndOfWord;
    }
}
```

---

## Time Complexity Summary

| Operation | Binary Tree | BST (Balanced) | BST (Worst) |
|-----------|-------------|----------------|-------------|
| Search | O(n) | O(log n) | O(n) |
| Insert | O(n) | O(log n) | O(n) |
| Delete | O(n) | O(log n) | O(n) |
| Traversal | O(n) | O(n) | O(n) |

---

## Quick Reference

```java
// Node structure
class TreeNode {
    int data;
    TreeNode left, right;
}

// BST operations
BST bst = new BST();
bst.insert(50);
boolean found = bst.search(30);
bst.delete(20);

// Traversals
inorder(root);     // Left → Root → Right
preorder(root);    // Root → Left → Right
postorder(root);   // Left → Right → Root
levelOrder(root);  // Level by level (BFS)

// Common operations
int height = maxDepth(root);
boolean balanced = isBalanced(root);
boolean valid = isValidBST(root);
int diameter = diameterOfBinaryTree(root);
```

---

**Key Takeaways:**
- 🎯 **Hierarchical** structure with no cycles
- 🎯 **Binary Tree** - at most 2 children
- 🎯 **BST** - ordered for fast search
- 🎯 **Traversals** - Inorder, Preorder, Postorder, Level Order
- 🎯 **Balanced trees** - O(log n) operations
- 🎯 **Applications** - File systems, databases, expression parsing
