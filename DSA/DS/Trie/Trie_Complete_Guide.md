# Trie in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Trie?](#what-is-a-trie)
2. [Implementation](#implementation)
3. [Common Operations](#common-operations)
4. [Common Problems](#common-problems)
5. [Applications](#applications)

---

# What is a Trie?

A **Trie** (pronounced "try") is a tree data structure used to store strings efficiently, also called **Prefix Tree**.

**Visual Representation:**
```
Insert: "cat", "car", "card", "dog"

        (root)
        /    \
       c      d
       |      |
       a      o
      / \     |
     t   r    g
         |
         d

Each path from root to leaf = one word
Common prefixes share nodes
```

**Key Features:**
- ✅ Fast prefix search - O(m) where m = word length
- ✅ Efficient autocomplete
- ✅ No hash collisions
- ✅ Lexicographic ordering
- ❌ More memory than hash table

**Structure:**
```
TrieNode:
├─ children[26]  (for a-z)
├─ isEndOfWord (boolean)
└─ Optional: count, value

Example:
Insert "cat":
  root → c → a → t (isEnd=true)
  
Insert "car":
  root → c → a → r (isEnd=true)
           ↑
      (shares c→a)
```

---

# Implementation

## Basic Trie

```java
class TrieNode {
    TrieNode[] children;
    boolean isEndOfWord;
    
    public TrieNode() {
        children = new TrieNode[26];  // For 'a' to 'z'
        isEndOfWord = false;
    }
}

class Trie {
    private TrieNode root;
    
    public Trie() {
        root = new TrieNode();
    }
    
    // Insert word - O(m) where m = word length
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
    
    // Search exact word - O(m)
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
    
    // Search prefix - O(m)
    public boolean startsWith(String prefix) {
        TrieNode node = root;
        
        for (char c : prefix.toCharArray()) {
            int index = c - 'a';
            
            if (node.children[index] == null) {
                return false;
            }
            
            node = node.children[index];
        }
        
        return true;  // Prefix exists
    }
    
    // Delete word - O(m)
    public boolean delete(String word) {
        return delete(root, word, 0);
    }
    
    private boolean delete(TrieNode node, String word, int index) {
        if (index == word.length()) {
            if (!node.isEndOfWord) {
                return false;  // Word doesn't exist
            }
            
            node.isEndOfWord = false;
            
            // Check if node has children
            return isEmpty(node);
        }
        
        int charIndex = word.charAt(index) - 'a';
        TrieNode child = node.children[charIndex];
        
        if (child == null) {
            return false;  // Word doesn't exist
        }
        
        boolean shouldDeleteChild = delete(child, word, index + 1);
        
        if (shouldDeleteChild) {
            node.children[charIndex] = null;
            return !node.isEndOfWord && isEmpty(node);
        }
        
        return false;
    }
    
    private boolean isEmpty(TrieNode node) {
        for (TrieNode child : node.children) {
            if (child != null) {
                return false;
            }
        }
        return true;
    }
    
    // Count words with prefix
    public int countWordsWithPrefix(String prefix) {
        TrieNode node = root;
        
        for (char c : prefix.toCharArray()) {
            int index = c - 'a';
            if (node.children[index] == null) {
                return 0;
            }
            node = node.children[index];
        }
        
        return countWords(node);
    }
    
    private int countWords(TrieNode node) {
        if (node == null) return 0;
        
        int count = node.isEndOfWord ? 1 : 0;
        
        for (TrieNode child : node.children) {
            count += countWords(child);
        }
        
        return count;
    }
    
    // Get all words with prefix
    public List<String> getAllWordsWithPrefix(String prefix) {
        List<String> words = new ArrayList<>();
        TrieNode node = root;
        
        for (char c : prefix.toCharArray()) {
            int index = c - 'a';
            if (node.children[index] == null) {
                return words;
            }
            node = node.children[index];
        }
        
        collectWords(node, prefix, words);
        return words;
    }
    
    private void collectWords(TrieNode node, String prefix, List<String> words) {
        if (node.isEndOfWord) {
            words.add(prefix);
        }
        
        for (int i = 0; i < 26; i++) {
            if (node.children[i] != null) {
                collectWords(node.children[i], prefix + (char)('a' + i), words);
            }
        }
    }
    
    // Display all words
    public void display() {
        displayHelper(root, "");
    }
    
    private void displayHelper(TrieNode node, String prefix) {
        if (node.isEndOfWord) {
            System.out.println(prefix);
        }
        
        for (int i = 0; i < 26; i++) {
            if (node.children[i] != null) {
                displayHelper(node.children[i], prefix + (char)('a' + i));
            }
        }
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Trie trie = new Trie();
        
        trie.insert("cat");
        trie.insert("car");
        trie.insert("card");
        trie.insert("dog");
        
        System.out.println(trie.search("cat"));      // true
        System.out.println(trie.search("can"));      // false
        System.out.println(trie.startsWith("ca"));   // true
        System.out.println(trie.startsWith("do"));   // true
        
        System.out.println("\nAll words:");
        trie.display();  // car, card, cat, dog
        
        System.out.println("\nWords with prefix 'ca':");
        List<String> words = trie.getAllWordsWithPrefix("ca");
        System.out.println(words);  // [car, card, cat]
    }
}
```

---

# Common Operations

## 1. Autocomplete

```java
public List<String> autocomplete(String prefix) {
    List<String> suggestions = new ArrayList<>();
    TrieNode node = root;
    
    // Navigate to prefix node
    for (char c : prefix.toCharArray()) {
        int index = c - 'a';
        if (node.children[index] == null) {
            return suggestions;  // No suggestions
        }
        node = node.children[index];
    }
    
    // Collect all words from this node
    collectWords(node, prefix, suggestions);
    return suggestions;
}

// Example:
// Dictionary: ["apple", "app", "apply", "banana"]
// autocomplete("app") → ["app", "apple", "apply"]
```

## 2. Longest Common Prefix

```java
public String longestCommonPrefix(String[] words) {
    if (words == null || words.length == 0) return "";
    
    // Insert all words
    for (String word : words) {
        insert(word);
    }
    
    StringBuilder prefix = new StringBuilder();
    TrieNode node = root;
    
    while (true) {
        int childCount = 0;
        int childIndex = -1;
        
        for (int i = 0; i < 26; i++) {
            if (node.children[i] != null) {
                childCount++;
                childIndex = i;
            }
        }
        
        if (childCount != 1 || node.isEndOfWord) {
            break;
        }
        
        prefix.append((char)('a' + childIndex));
        node = node.children[childIndex];
    }
    
    return prefix.toString();
}

// Example:
// ["flower", "flow", "flight"]
// Output: "fl"
```

## 3. Word Break

```java
public boolean wordBreak(String s, List<String> wordDict) {
    Trie trie = new Trie();
    for (String word : wordDict) {
        trie.insert(word);
    }
    
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;
    
    for (int i = 0; i < s.length(); i++) {
        if (!dp[i]) continue;
        
        TrieNode node = root;
        for (int j = i; j < s.length(); j++) {
            int index = s.charAt(j) - 'a';
            if (node.children[index] == null) break;
            
            node = node.children[index];
            if (node.isEndOfWord) {
                dp[j + 1] = true;
            }
        }
    }
    
    return dp[s.length()];
}

// Example:
// s = "leetcode", wordDict = ["leet", "code"]
// Output: true (can be broken as "leet code")
```

---

# Common Problems

## Problem 1: Implement Trie (Prefix Tree)

```java
// Already implemented above - basic Trie with insert, search, startsWith
```

## Problem 2: Word Search II

```java
public List<String> findWords(char[][] board, String[] words) {
    List<String> result = new ArrayList<>();
    Trie trie = new Trie();
    
    // Insert all words into trie
    for (String word : words) {
        trie.insert(word);
    }
    
    int rows = board.length;
    int cols = board[0].length;
    boolean[][] visited = new boolean[rows][cols];
    
    // Try starting from each cell
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            dfs(board, i, j, root, "", result, visited);
        }
    }
    
    return result;
}

private void dfs(char[][] board, int i, int j, TrieNode node, 
                 String word, List<String> result, boolean[][] visited) {
    
    if (i < 0 || i >= board.length || j < 0 || j >= board[0].length || 
        visited[i][j]) {
        return;
    }
    
    char c = board[i][j];
    int index = c - 'a';
    
    if (node.children[index] == null) return;
    
    node = node.children[index];
    word += c;
    
    if (node.isEndOfWord) {
        result.add(word);
        node.isEndOfWord = false;  // Avoid duplicates
    }
    
    visited[i][j] = true;
    
    // Try all 4 directions
    dfs(board, i + 1, j, node, word, result, visited);
    dfs(board, i - 1, j, node, word, result, visited);
    dfs(board, i, j + 1, node, word, result, visited);
    dfs(board, i, j - 1, node, word, result, visited);
    
    visited[i][j] = false;
}
```

## Problem 3: Replace Words

```java
public String replaceWords(List<String> dictionary, String sentence) {
    Trie trie = new Trie();
    for (String root : dictionary) {
        trie.insert(root);
    }
    
    String[] words = sentence.split(" ");
    StringBuilder result = new StringBuilder();
    
    for (String word : words) {
        String replacement = findRoot(trie, word);
        result.append(replacement).append(" ");
    }
    
    return result.toString().trim();
}

private String findRoot(Trie trie, String word) {
    TrieNode node = trie.root;
    StringBuilder prefix = new StringBuilder();
    
    for (char c : word.toCharArray()) {
        int index = c - 'a';
        
        if (node.children[index] == null) {
            return word;  // No root found
        }
        
        prefix.append(c);
        node = node.children[index];
        
        if (node.isEndOfWord) {
            return prefix.toString();  // Root found
        }
    }
    
    return word;
}

// Example:
// dictionary = ["cat", "bat", "rat"]
// sentence = "the cattle was rattled by the battery"
// Output: "the cat was rat by the bat"
```

## Problem 4: Design Add and Search Words

```java
class WordDictionary {
    private TrieNode root;
    
    public WordDictionary() {
        root = new TrieNode();
    }
    
    public void addWord(String word) {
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
        return searchHelper(word, 0, root);
    }
    
    private boolean searchHelper(String word, int index, TrieNode node) {
        if (index == word.length()) {
            return node.isEndOfWord;
        }
        
        char c = word.charAt(index);
        
        if (c == '.') {
            // Try all possible characters
            for (TrieNode child : node.children) {
                if (child != null && searchHelper(word, index + 1, child)) {
                    return true;
                }
            }
            return false;
        } else {
            int charIndex = c - 'a';
            if (node.children[charIndex] == null) {
                return false;
            }
            return searchHelper(word, index + 1, node.children[charIndex]);
        }
    }
}

// Example:
// addWord("bad")
// addWord("dad")
// addWord("mad")
// search("pad") → false
// search(".ad") → true
// search("b..") → true
```

## Problem 5: Palindrome Pairs

```java
public List<List<Integer>> palindromePairs(String[] words) {
    List<List<Integer>> result = new ArrayList<>();
    Trie trie = new Trie();
    
    // Insert reversed words
    for (int i = 0; i < words.length; i++) {
        String reversed = new StringBuilder(words[i]).reverse().toString();
        trie.insertWithIndex(reversed, i);
    }
    
    // Check each word
    for (int i = 0; i < words.length; i++) {
        List<Integer> matches = trie.searchPalindrome(words[i], i);
        for (int j : matches) {
            result.add(Arrays.asList(i, j));
        }
    }
    
    return result;
}

// Example:
// ["bat", "tab", "cat"]
// Output: [[0,1],[1,0]] (bat+tab, tab+bat are palindromes)
```

---

# Applications

## 1. Spell Checker

```java
class SpellChecker {
    private Trie dictionary;
    
    public SpellChecker() {
        dictionary = new Trie();
    }
    
    public void addWord(String word) {
        dictionary.insert(word.toLowerCase());
    }
    
    public boolean isCorrect(String word) {
        return dictionary.search(word.toLowerCase());
    }
    
    public List<String> getSuggestions(String word) {
        // Get words with similar prefix
        return dictionary.getAllWordsWithPrefix(word.substring(0, 2));
    }
}
```

## 2. Phone Directory (T9)

```java
class PhoneDirectory {
    private Trie trie = new Trie();
    
    public void addContact(String name) {
        trie.insert(name.toLowerCase());
    }
    
    public List<String> search(String digits) {
        // Map digits to letters (2→abc, 3→def, etc.)
        String[] mapping = {"", "", "abc", "def", "ghi", "jkl", 
                          "mno", "pqrs", "tuv", "wxyz"};
        
        List<String> results = new ArrayList<>();
        searchHelper(digits, 0, "", mapping, results);
        return results;
    }
    
    private void searchHelper(String digits, int index, String current,
                             String[] mapping, List<String> results) {
        if (index == digits.length()) {
            if (trie.search(current)) {
                results.add(current);
            }
            return;
        }
        
        String letters = mapping[digits.charAt(index) - '0'];
        for (char c : letters.toCharArray()) {
            searchHelper(digits, index + 1, current + c, mapping, results);
        }
    }
}
```

## 3. IP Routing (Longest Prefix Match)

```java
class IPRouter {
    private Trie trie = new Trie();
    
    public void addRoute(String ipPrefix, String nextHop) {
        trie.insert(ipPrefix);
    }
    
    public String findRoute(String ip) {
        // Find longest matching prefix
        return trie.longestPrefix(ip);
    }
}
```

---

## Time Complexity Summary

| Operation | Time Complexity | Space |
|-----------|----------------|-------|
| Insert | O(m) | O(m) |
| Search | O(m) | O(1) |
| Delete | O(m) | O(1) |
| StartsWith | O(m) | O(1) |
| Autocomplete | O(p + n) | O(n) |

m = length of word  
p = length of prefix  
n = number of results

---

## Quick Reference

```java
// Create Trie
Trie trie = new Trie();

// Insert word
trie.insert("hello");

// Search exact word
boolean found = trie.search("hello");  // true

// Search prefix
boolean hasPrefix = trie.startsWith("hel");  // true

// Delete word
trie.delete("hello");

// Autocomplete
List<String> suggestions = trie.autocomplete("app");

// Get all words
trie.display();
```

---

**Key Takeaways:**
- 🎯 **O(m)** operations where m = word length
- 🎯 **Prefix search** in O(m) time
- 🎯 **No hash collisions** unlike HashMap
- 🎯 **Space efficient** for common prefixes
- 🎯 Perfect for **autocomplete**, **spell check**, **IP routing**
- 🎯 Used in **search engines**, **dictionaries**, **contact lists**
