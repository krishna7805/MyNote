# Java Practical Examples
## Real-World Code Examples & Interview Problems

---

## Table of Contents
1. [String Manipulation](#string-manipulation)
2. [Array Operations](#array-operations)
3. [Collection Operations](#collection-operations)
4. [Object-Oriented Design](#object-oriented-design)
5. [File Operations](#file-operations)
6. [Exception Handling Examples](#exception-handling-examples)
7. [Multithreading Examples](#multithreading-examples)
8. [Stream API Examples](#stream-api-examples)
9. [Design Patterns](#design-patterns)
10. [Algorithm Problems](#algorithm-problems)

---

# String Manipulation

## Example 1: String Reversal

```java
public class StringReversal {
    // Method 1: Using StringBuilder
    public static String reverse1(String str) {
        return new StringBuilder(str).reverse().toString();
    }
    
    // Method 2: Using char array
    public static String reverse2(String str) {
        char[] chars = str.toCharArray();
        int left = 0;
        int right = chars.length - 1;
        
        while (left < right) {
            char temp = chars[left];
            chars[left] = chars[right];
            chars[right] = temp;
            left++;
            right--;
        }
        
        return new String(chars);
    }
    
    // Method 3: Using recursion
    public static String reverse3(String str) {
        if (str.isEmpty()) {
            return str;
        }
        return reverse3(str.substring(1)) + str.charAt(0);
    }
    
    public static void main(String[] args) {
        String input = "Hello World";
        System.out.println(reverse1(input));  // "dlroW olleH"
        System.out.println(reverse2(input));  // "dlroW olleH"
        System.out.println(reverse3(input));  // "dlroW olleH"
    }
}
```

## Example 2: Palindrome Check

```java
public class PalindromeCheck {
    // Method 1: Using two pointers
    public static boolean isPalindrome1(String str) {
        str = str.toLowerCase().replaceAll("[^a-z0-9]", "");
        int left = 0;
        int right = str.length() - 1;
        
        while (left < right) {
            if (str.charAt(left) != str.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }
    
    // Method 2: Using StringBuilder
    public static boolean isPalindrome2(String str) {
        str = str.toLowerCase().replaceAll("[^a-z0-9]", "");
        String reversed = new StringBuilder(str).reverse().toString();
        return str.equals(reversed);
    }
    
    public static void main(String[] args) {
        System.out.println(isPalindrome1("A man, a plan, a canal: Panama"));  // true
        System.out.println(isPalindrome1("race a car"));  // false
        System.out.println(isPalindrome2("madam"));  // true
    }
}
```

## Example 3: Anagram Check

```java
import java.util.*;

public class AnagramCheck {
    // Method 1: Sorting
    public static boolean isAnagram1(String s1, String s2) {
        if (s1.length() != s2.length()) {
            return false;
        }
        
        char[] arr1 = s1.toLowerCase().toCharArray();
        char[] arr2 = s2.toLowerCase().toCharArray();
        Arrays.sort(arr1);
        Arrays.sort(arr2);
        
        return Arrays.equals(arr1, arr2);
    }
    
    // Method 2: Frequency counting
    public static boolean isAnagram2(String s1, String s2) {
        if (s1.length() != s2.length()) {
            return false;
        }
        
        Map<Character, Integer> map = new HashMap<>();
        
        for (char c : s1.toLowerCase().toCharArray()) {
            map.put(c, map.getOrDefault(c, 0) + 1);
        }
        
        for (char c : s2.toLowerCase().toCharArray()) {
            if (!map.containsKey(c) || map.get(c) == 0) {
                return false;
            }
            map.put(c, map.get(c) - 1);
        }
        
        return true;
    }
    
    public static void main(String[] args) {
        System.out.println(isAnagram1("listen", "silent"));  // true
        System.out.println(isAnagram2("hello", "world"));    // false
    }
}
```

## Example 4: First Non-Repeating Character

```java
import java.util.*;

public class FirstNonRepeating {
    public static Character findFirst(String str) {
        Map<Character, Integer> frequency = new LinkedHashMap<>();
        
        // Count frequency
        for (char c : str.toCharArray()) {
            frequency.put(c, frequency.getOrDefault(c, 0) + 1);
        }
        
        // Find first with count 1
        for (Map.Entry<Character, Integer> entry : frequency.entrySet()) {
            if (entry.getValue() == 1) {
                return entry.getKey();
            }
        }
        
        return null;
    }
    
    public static void main(String[] args) {
        System.out.println(findFirst("aabbccdef"));  // 'd'
        System.out.println(findFirst("aabbcc"));     // null
        System.out.println(findFirst("hello"));      // 'h'
    }
}
```

## Example 5: String Compression

```java
public class StringCompression {
    public static String compress(String str) {
        if (str == null || str.isEmpty()) {
            return str;
        }
        
        StringBuilder compressed = new StringBuilder();
        int count = 1;
        
        for (int i = 0; i < str.length(); i++) {
            if (i + 1 < str.length() && str.charAt(i) == str.charAt(i + 1)) {
                count++;
            } else {
                compressed.append(str.charAt(i));
                if (count > 1) {
                    compressed.append(count);
                }
                count = 1;
            }
        }
        
        return compressed.length() < str.length() ? compressed.toString() : str;
    }
    
    public static void main(String[] args) {
        System.out.println(compress("aabcccccaaa"));  // "a2bc5a3"
        System.out.println(compress("abc"));          // "abc"
        System.out.println(compress("aabbcc"));       // "a2b2c2"
    }
}
```

---

# Array Operations

## Example 1: Find Maximum and Minimum

```java
public class FindMaxMin {
    public static class Result {
        int max;
        int min;
        
        public Result(int max, int min) {
            this.max = max;
            this.min = min;
        }
    }
    
    public static Result findMaxMin(int[] arr) {
        if (arr == null || arr.length == 0) {
            throw new IllegalArgumentException("Array is empty");
        }
        
        int max = arr[0];
        int min = arr[0];
        
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
            if (arr[i] < min) {
                min = arr[i];
            }
        }
        
        return new Result(max, min);
    }
    
    public static void main(String[] args) {
        int[] numbers = {5, 2, 8, 1, 9, 3};
        Result result = findMaxMin(numbers);
        System.out.println("Max: " + result.max);  // 9
        System.out.println("Min: " + result.min);  // 1
    }
}
```

## Example 2: Two Sum Problem

```java
import java.util.*;

public class TwoSum {
    // Method 1: Brute Force - O(n²)
    public static int[] twoSum1(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[]{i, j};
                }
            }
        }
        return new int[]{};
    }
    
    // Method 2: HashMap - O(n)
    public static int[] twoSum2(int[] nums, int target) {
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
    
    public static void main(String[] args) {
        int[] nums = {2, 7, 11, 15};
        int target = 9;
        
        int[] result = twoSum2(nums, target);
        System.out.println(Arrays.toString(result));  // [0, 1]
    }
}
```

## Example 3: Remove Duplicates from Sorted Array

```java
public class RemoveDuplicates {
    public static int removeDuplicates(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }
        
        int uniqueIndex = 0;
        
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] != nums[uniqueIndex]) {
                uniqueIndex++;
                nums[uniqueIndex] = nums[i];
            }
        }
        
        return uniqueIndex + 1;
    }
    
    public static void main(String[] args) {
        int[] nums = {1, 1, 2, 2, 3, 4, 4, 5};
        int length = removeDuplicates(nums);
        
        System.out.print("Unique elements: ");
        for (int i = 0; i < length; i++) {
            System.out.print(nums[i] + " ");
        }
        // Output: 1 2 3 4 5
    }
}
```

## Example 4: Rotate Array

```java
public class RotateArray {
    // Rotate array to the right by k steps
    public static void rotate(int[] nums, int k) {
        k = k % nums.length;  // Handle k > length
        
        // Reverse entire array
        reverse(nums, 0, nums.length - 1);
        
        // Reverse first k elements
        reverse(nums, 0, k - 1);
        
        // Reverse remaining elements
        reverse(nums, k, nums.length - 1);
    }
    
    private static void reverse(int[] nums, int start, int end) {
        while (start < end) {
            int temp = nums[start];
            nums[start] = nums[end];
            nums[end] = temp;
            start++;
            end--;
        }
    }
    
    public static void main(String[] args) {
        int[] nums = {1, 2, 3, 4, 5, 6, 7};
        rotate(nums, 3);
        System.out.println(Arrays.toString(nums));  // [5, 6, 7, 1, 2, 3, 4]
    }
}
```

## Example 5: Merge Sorted Arrays

```java
public class MergeSortedArrays {
    public static int[] merge(int[] arr1, int[] arr2) {
        int[] result = new int[arr1.length + arr2.length];
        int i = 0, j = 0, k = 0;
        
        while (i < arr1.length && j < arr2.length) {
            if (arr1[i] <= arr2[j]) {
                result[k++] = arr1[i++];
            } else {
                result[k++] = arr2[j++];
            }
        }
        
        // Copy remaining elements from arr1
        while (i < arr1.length) {
            result[k++] = arr1[i++];
        }
        
        // Copy remaining elements from arr2
        while (j < arr2.length) {
            result[k++] = arr2[j++];
        }
        
        return result;
    }
    
    public static void main(String[] args) {
        int[] arr1 = {1, 3, 5, 7};
        int[] arr2 = {2, 4, 6, 8};
        int[] merged = merge(arr1, arr2);
        System.out.println(Arrays.toString(merged));  // [1, 2, 3, 4, 5, 6, 7, 8]
    }
}
```

---

# Collection Operations

## Example 1: Group Anagrams

```java
import java.util.*;

public class GroupAnagrams {
    public static List<List<String>> groupAnagrams(String[] words) {
        Map<String, List<String>> map = new HashMap<>();
        
        for (String word : words) {
            char[] chars = word.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);
            
            map.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
        }
        
        return new ArrayList<>(map.values());
    }
    
    public static void main(String[] args) {
        String[] words = {"eat", "tea", "tan", "ate", "nat", "bat"};
        List<List<String>> groups = groupAnagrams(words);
        
        for (List<String> group : groups) {
            System.out.println(group);
        }
        // Output:
        // [eat, tea, ate]
        // [tan, nat]
        // [bat]
    }
}
```

## Example 2: Find Intersection and Union

```java
import java.util.*;

public class SetOperations {
    public static Set<Integer> intersection(Set<Integer> set1, Set<Integer> set2) {
        Set<Integer> result = new HashSet<>(set1);
        result.retainAll(set2);
        return result;
    }
    
    public static Set<Integer> union(Set<Integer> set1, Set<Integer> set2) {
        Set<Integer> result = new HashSet<>(set1);
        result.addAll(set2);
        return result;
    }
    
    public static Set<Integer> difference(Set<Integer> set1, Set<Integer> set2) {
        Set<Integer> result = new HashSet<>(set1);
        result.removeAll(set2);
        return result;
    }
    
    public static void main(String[] args) {
        Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5));
        Set<Integer> set2 = new HashSet<>(Arrays.asList(4, 5, 6, 7, 8));
        
        System.out.println("Intersection: " + intersection(set1, set2));  // [4, 5]
        System.out.println("Union: " + union(set1, set2));                // [1, 2, 3, 4, 5, 6, 7, 8]
        System.out.println("Difference: " + difference(set1, set2));      // [1, 2, 3]
    }
}
```

## Example 3: LRU Cache Implementation

```java
import java.util.*;

public class LRUCache {
    private int capacity;
    private LinkedHashMap<Integer, Integer> cache;
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.cache = new LinkedHashMap<Integer, Integer>(capacity, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
                return size() > capacity;
            }
        };
    }
    
    public int get(int key) {
        return cache.getOrDefault(key, -1);
    }
    
    public void put(int key, int value) {
        cache.put(key, value);
    }
    
    public static void main(String[] args) {
        LRUCache cache = new LRUCache(2);
        cache.put(1, 1);
        cache.put(2, 2);
        System.out.println(cache.get(1));  // 1
        cache.put(3, 3);  // Evicts key 2
        System.out.println(cache.get(2));  // -1 (not found)
        cache.put(4, 4);  // Evicts key 1
        System.out.println(cache.get(1));  // -1 (not found)
        System.out.println(cache.get(3));  // 3
        System.out.println(cache.get(4));  // 4
    }
}
```

## Example 4: Top K Frequent Elements

```java
import java.util.*;

public class TopKFrequent {
    public static List<Integer> topKFrequent(int[] nums, int k) {
        // Count frequency
        Map<Integer, Integer> frequency = new HashMap<>();
        for (int num : nums) {
            frequency.put(num, frequency.getOrDefault(num, 0) + 1);
        }
        
        // Use min heap to keep top k elements
        PriorityQueue<Map.Entry<Integer, Integer>> heap = 
            new PriorityQueue<>((a, b) -> a.getValue() - b.getValue());
        
        for (Map.Entry<Integer, Integer> entry : frequency.entrySet()) {
            heap.offer(entry);
            if (heap.size() > k) {
                heap.poll();
            }
        }
        
        // Extract result
        List<Integer> result = new ArrayList<>();
        while (!heap.isEmpty()) {
            result.add(heap.poll().getKey());
        }
        
        return result;
    }
    
    public static void main(String[] args) {
        int[] nums = {1, 1, 1, 2, 2, 3};
        int k = 2;
        System.out.println(topKFrequent(nums, k));  // [1, 2]
    }
}
```

## Example 5: Valid Parentheses

```java
import java.util.*;

public class ValidParentheses {
    public static boolean isValid(String s) {
        Stack<Character> stack = new Stack<>();
        Map<Character, Character> pairs = new HashMap<>();
        pairs.put(')', '(');
        pairs.put('}', '{');
        pairs.put(']', '[');
        
        for (char c : s.toCharArray()) {
            if (c == '(' || c == '{' || c == '[') {
                stack.push(c);
            } else {
                if (stack.isEmpty() || stack.pop() != pairs.get(c)) {
                    return false;
                }
            }
        }
        
        return stack.isEmpty();
    }
    
    public static void main(String[] args) {
        System.out.println(isValid("()"));        // true
        System.out.println(isValid("()[]{}"));    // true
        System.out.println(isValid("(]"));        // false
        System.out.println(isValid("([)]"));      // false
        System.out.println(isValid("{[]}"));      // true
    }
}
```

---

# Object-Oriented Design

## Example 1: Bank Account System

```java
// Account hierarchy
abstract class Account {
    protected String accountNumber;
    protected String accountHolder;
    protected double balance;
    
    public Account(String accountNumber, String accountHolder, double initialBalance) {
        this.accountNumber = accountNumber;
        this.accountHolder = accountHolder;
        this.balance = initialBalance;
    }
    
    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        balance += amount;
        System.out.println("Deposited: $" + amount);
    }
    
    public abstract void withdraw(double amount);
    
    public double getBalance() {
        return balance;
    }
    
    public void displayInfo() {
        System.out.println("Account: " + accountNumber);
        System.out.println("Holder: " + accountHolder);
        System.out.println("Balance: $" + balance);
    }
}

class SavingsAccount extends Account {
    private double interestRate;
    private static final double MIN_BALANCE = 100.0;
    
    public SavingsAccount(String accountNumber, String accountHolder, 
                         double initialBalance, double interestRate) {
        super(accountNumber, accountHolder, initialBalance);
        this.interestRate = interestRate;
    }
    
    @Override
    public void withdraw(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        if (balance - amount < MIN_BALANCE) {
            throw new IllegalArgumentException("Insufficient balance. Minimum balance: $" + MIN_BALANCE);
        }
        balance -= amount;
        System.out.println("Withdrawn: $" + amount);
    }
    
    public void applyInterest() {
        double interest = balance * interestRate / 100;
        balance += interest;
        System.out.println("Interest applied: $" + interest);
    }
}

class CheckingAccount extends Account {
    private double overdraftLimit;
    
    public CheckingAccount(String accountNumber, String accountHolder, 
                          double initialBalance, double overdraftLimit) {
        super(accountNumber, accountHolder, initialBalance);
        this.overdraftLimit = overdraftLimit;
    }
    
    @Override
    public void withdraw(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        if (balance - amount < -overdraftLimit) {
            throw new IllegalArgumentException("Overdraft limit exceeded");
        }
        balance -= amount;
        System.out.println("Withdrawn: $" + amount);
    }
}

class Bank {
    private Map<String, Account> accounts;
    
    public Bank() {
        this.accounts = new HashMap<>();
    }
    
    public void addAccount(Account account) {
        accounts.put(account.accountNumber, account);
    }
    
    public Account getAccount(String accountNumber) {
        return accounts.get(accountNumber);
    }
    
    public void transfer(String fromAccount, String toAccount, double amount) {
        Account from = accounts.get(fromAccount);
        Account to = accounts.get(toAccount);
        
        if (from == null || to == null) {
            throw new IllegalArgumentException("Invalid account number");
        }
        
        from.withdraw(amount);
        to.deposit(amount);
        System.out.println("Transferred $" + amount + " from " + fromAccount + " to " + toAccount);
    }
}

public class BankingSystem {
    public static void main(String[] args) {
        Bank bank = new Bank();
        
        SavingsAccount savings = new SavingsAccount("SA001", "Alice", 1000, 2.5);
        CheckingAccount checking = new CheckingAccount("CA001", "Bob", 500, 200);
        
        bank.addAccount(savings);
        bank.addAccount(checking);
        
        savings.deposit(500);
        savings.withdraw(200);
        savings.applyInterest();
        savings.displayInfo();
        
        checking.withdraw(600);  // Uses overdraft
        checking.displayInfo();
        
        bank.transfer("SA001", "CA001", 300);
    }
}
```

## Example 2: Library Management System

```java
import java.time.LocalDate;
import java.util.*;

class Book {
    private String isbn;
    private String title;
    private String author;
    private boolean available;
    
    public Book(String isbn, String title, String author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.available = true;
    }
    
    public String getIsbn() { return isbn; }
    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public boolean isAvailable() { return available; }
    public void setAvailable(boolean available) { this.available = available; }
    
    @Override
    public String toString() {
        return title + " by " + author + " (ISBN: " + isbn + ")";
    }
}

class Member {
    private String memberId;
    private String name;
    private List<Book> borrowedBooks;
    private static final int MAX_BOOKS = 5;
    
    public Member(String memberId, String name) {
        this.memberId = memberId;
        this.name = name;
        this.borrowedBooks = new ArrayList<>();
    }
    
    public String getMemberId() { return memberId; }
    public String getName() { return name; }
    public List<Book> getBorrowedBooks() { return borrowedBooks; }
    
    public boolean canBorrow() {
        return borrowedBooks.size() < MAX_BOOKS;
    }
    
    public void borrowBook(Book book) {
        borrowedBooks.add(book);
    }
    
    public void returnBook(Book book) {
        borrowedBooks.remove(book);
    }
}

class Transaction {
    private Member member;
    private Book book;
    private LocalDate borrowDate;
    private LocalDate dueDate;
    private LocalDate returnDate;
    
    public Transaction(Member member, Book book) {
        this.member = member;
        this.book = book;
        this.borrowDate = LocalDate.now();
        this.dueDate = borrowDate.plusDays(14);
    }
    
    public void markReturned() {
        this.returnDate = LocalDate.now();
    }
    
    public boolean isOverdue() {
        return returnDate == null && LocalDate.now().isAfter(dueDate);
    }
    
    public long getOverdueDays() {
        if (!isOverdue()) return 0;
        return java.time.temporal.ChronoUnit.DAYS.between(dueDate, LocalDate.now());
    }
}

class Library {
    private Map<String, Book> books;
    private Map<String, Member> members;
    private List<Transaction> transactions;
    
    public Library() {
        this.books = new HashMap<>();
        this.members = new HashMap<>();
        this.transactions = new ArrayList<>();
    }
    
    public void addBook(Book book) {
        books.put(book.getIsbn(), book);
    }
    
    public void registerMember(Member member) {
        members.put(member.getMemberId(), member);
    }
    
    public void borrowBook(String memberId, String isbn) {
        Member member = members.get(memberId);
        Book book = books.get(isbn);
        
        if (member == null) {
            System.out.println("Member not found");
            return;
        }
        
        if (book == null) {
            System.out.println("Book not found");
            return;
        }
        
        if (!book.isAvailable()) {
            System.out.println("Book is not available");
            return;
        }
        
        if (!member.canBorrow()) {
            System.out.println("Member has reached maximum borrowing limit");
            return;
        }
        
        book.setAvailable(false);
        member.borrowBook(book);
        transactions.add(new Transaction(member, book));
        
        System.out.println(member.getName() + " borrowed " + book.getTitle());
    }
    
    public void returnBook(String memberId, String isbn) {
        Member member = members.get(memberId);
        Book book = books.get(isbn);
        
        if (member == null || book == null) {
            System.out.println("Invalid member or book");
            return;
        }
        
        book.setAvailable(true);
        member.returnBook(book);
        
        // Find and mark transaction as returned
        for (Transaction transaction : transactions) {
            if (transaction.member == member && transaction.book == book && 
                transaction.returnDate == null) {
                transaction.markReturned();
                
                if (transaction.getOverdueDays() > 0) {
                    double fine = transaction.getOverdueDays() * 1.0;  // $1 per day
                    System.out.println("Book returned late. Fine: $" + fine);
                } else {
                    System.out.println("Book returned on time");
                }
                break;
            }
        }
        
        System.out.println(member.getName() + " returned " + book.getTitle());
    }
    
    public void displayAvailableBooks() {
        System.out.println("\nAvailable Books:");
        books.values().stream()
             .filter(Book::isAvailable)
             .forEach(System.out::println);
    }
}

public class LibraryManagementSystem {
    public static void main(String[] args) {
        Library library = new Library();
        
        // Add books
        library.addBook(new Book("ISBN001", "Java Programming", "John Doe"));
        library.addBook(new Book("ISBN002", "Design Patterns", "Gang of Four"));
        library.addBook(new Book("ISBN003", "Clean Code", "Robert Martin"));
        
        // Register members
        library.registerMember(new Member("M001", "Alice"));
        library.registerMember(new Member("M002", "Bob"));
        
        // Borrow books
        library.borrowBook("M001", "ISBN001");
        library.borrowBook("M002", "ISBN002");
        
        library.displayAvailableBooks();
        
        // Return books
        library.returnBook("M001", "ISBN001");
        
        library.displayAvailableBooks();
    }
}
```

## Example 3: Vehicle Rental System

```java
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.*;

abstract class Vehicle {
    protected String vehicleId;
    protected String brand;
    protected String model;
    protected double dailyRate;
    protected boolean available;
    
    public Vehicle(String vehicleId, String brand, String model, double dailyRate) {
        this.vehicleId = vehicleId;
        this.brand = brand;
        this.model = model;
        this.dailyRate = dailyRate;
        this.available = true;
    }
    
    public abstract double calculateRentalCost(int days);
    
    public String getVehicleId() { return vehicleId; }
    public boolean isAvailable() { return available; }
    public void setAvailable(boolean available) { this.available = available; }
    
    @Override
    public String toString() {
        return brand + " " + model + " (ID: " + vehicleId + ")";
    }
}

class Car extends Vehicle {
    private int seats;
    
    public Car(String vehicleId, String brand, String model, double dailyRate, int seats) {
        super(vehicleId, brand, model, dailyRate);
        this.seats = seats;
    }
    
    @Override
    public double calculateRentalCost(int days) {
        double cost = dailyRate * days;
        if (days > 7) {
            cost *= 0.9;  // 10% discount for weekly rentals
        }
        return cost;
    }
}

class Motorcycle extends Vehicle {
    private int engineCC;
    
    public Motorcycle(String vehicleId, String brand, String model, double dailyRate, int engineCC) {
        super(vehicleId, brand, model, dailyRate);
        this.engineCC = engineCC;
    }
    
    @Override
    public double calculateRentalCost(int days) {
        return dailyRate * days;
    }
}

class Truck extends Vehicle {
    private double loadCapacity;
    
    public Truck(String vehicleId, String brand, String model, double dailyRate, double loadCapacity) {
        super(vehicleId, brand, model, dailyRate);
        this.loadCapacity = loadCapacity;
    }
    
    @Override
    public double calculateRentalCost(int days) {
        double cost = dailyRate * days;
        if (loadCapacity > 5.0) {
            cost += 20 * days;  // Additional charge for large trucks
        }
        return cost;
    }
}

class Customer {
    private String customerId;
    private String name;
    private String licenseNumber;
    
    public Customer(String customerId, String name, String licenseNumber) {
        this.customerId = customerId;
        this.name = name;
        this.licenseNumber = licenseNumber;
    }
    
    public String getCustomerId() { return customerId; }
    public String getName() { return name; }
}

class Rental {
    private Customer customer;
    private Vehicle vehicle;
    private LocalDate startDate;
    private LocalDate endDate;
    private double totalCost;
    
    public Rental(Customer customer, Vehicle vehicle, LocalDate startDate, int days) {
        this.customer = customer;
        this.vehicle = vehicle;
        this.startDate = startDate;
        this.endDate = startDate.plusDays(days);
        this.totalCost = vehicle.calculateRentalCost(days);
    }
    
    public void displayRentalInfo() {
        System.out.println("\n--- Rental Information ---");
        System.out.println("Customer: " + customer.getName());
        System.out.println("Vehicle: " + vehicle);
        System.out.println("Start Date: " + startDate);
        System.out.println("End Date: " + endDate);
        System.out.println("Total Cost: $" + String.format("%.2f", totalCost));
    }
}

class RentalAgency {
    private Map<String, Vehicle> vehicles;
    private Map<String, Customer> customers;
    private List<Rental> rentals;
    
    public RentalAgency() {
        this.vehicles = new HashMap<>();
        this.customers = new HashMap<>();
        this.rentals = new ArrayList<>();
    }
    
    public void addVehicle(Vehicle vehicle) {
        vehicles.put(vehicle.getVehicleId(), vehicle);
    }
    
    public void registerCustomer(Customer customer) {
        customers.put(customer.getCustomerId(), customer);
    }
    
    public void rentVehicle(String customerId, String vehicleId, int days) {
        Customer customer = customers.get(customerId);
        Vehicle vehicle = vehicles.get(vehicleId);
        
        if (customer == null) {
            System.out.println("Customer not found");
            return;
        }
        
        if (vehicle == null) {
            System.out.println("Vehicle not found");
            return;
        }
        
        if (!vehicle.isAvailable()) {
            System.out.println("Vehicle is not available");
            return;
        }
        
        vehicle.setAvailable(false);
        Rental rental = new Rental(customer, vehicle, LocalDate.now(), days);
        rentals.add(rental);
        rental.displayRentalInfo();
    }
    
    public void displayAvailableVehicles() {
        System.out.println("\nAvailable Vehicles:");
        vehicles.values().stream()
                .filter(Vehicle::isAvailable)
                .forEach(System.out::println);
    }
}

public class VehicleRentalSystem {
    public static void main(String[] args) {
        RentalAgency agency = new RentalAgency();
        
        // Add vehicles
        agency.addVehicle(new Car("C001", "Toyota", "Camry", 50.0, 5));
        agency.addVehicle(new Car("C002", "Honda", "Civic", 45.0, 5));
        agency.addVehicle(new Motorcycle("M001", "Harley", "Sportster", 30.0, 883));
        agency.addVehicle(new Truck("T001", "Ford", "F-150", 80.0, 3.5));
        
        // Register customers
        agency.registerCustomer(new Customer("CU001", "Alice", "DL123456"));
        agency.registerCustomer(new Customer("CU002", "Bob", "DL789012"));
        
        // Rent vehicles
        agency.displayAvailableVehicles();
        agency.rentVehicle("CU001", "C001", 7);
        agency.rentVehicle("CU002", "M001", 3);
        agency.displayAvailableVehicles();
    }
}
```

---

# File Operations

## Example 1: Read and Write Text File

```java
import java.io.*;
import java.nio.file.*;
import java.util.*;

public class FileOperations {
    // Method 1: Using BufferedReader/Writer
    public static void writeFileBuffered(String filename, List<String> lines) {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(filename))) {
            for (String line : lines) {
                writer.write(line);
                writer.newLine();
            }
            System.out.println("File written successfully");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    public static List<String> readFileBuffered(String filename) {
        List<String> lines = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(filename))) {
            String line;
            while ((line = reader.readLine()) != null) {
                lines.add(line);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return lines;
    }
    
    // Method 2: Using Files class (Java 7+)
    public static void writeFileNIO(String filename, List<String> lines) {
        try {
            Files.write(Paths.get(filename), lines);
            System.out.println("File written successfully");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    public static List<String> readFileNIO(String filename) {
        try {
            return Files.readAllLines(Paths.get(filename));
        } catch (IOException e) {
            e.printStackTrace();
            return new ArrayList<>();
        }
    }
    
    // Method 3: Using Scanner
    public static void readFileScanner(String filename) {
        try (Scanner scanner = new Scanner(new File(filename))) {
            while (scanner.hasNextLine()) {
                String line = scanner.nextLine();
                System.out.println(line);
            }
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        List<String> content = Arrays.asList(
            "Line 1: Hello World",
            "Line 2: Java Programming",
            "Line 3: File Operations"
        );
        
        // Write file
        writeFileBuffered("output.txt", content);
        
        // Read file
        List<String> readLines = readFileBuffered("output.txt");
        readLines.forEach(System.out::println);
    }
}
```

## Example 2: Copy File

```java
import java.io.*;
import java.nio.file.*;

public class FileCopy {
    // Method 1: Using FileInputStream/FileOutputStream
    public static void copyFileStream(String source, String destination) {
        try (FileInputStream fis = new FileInputStream(source);
             FileOutputStream fos = new FileOutputStream(destination)) {
            
            byte[] buffer = new byte[1024];
            int length;
            
            while ((length = fis.read(buffer)) > 0) {
                fos.write(buffer, 0, length);
            }
            
            System.out.println("File copied successfully");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    // Method 2: Using Files.copy (Java 7+)
    public static void copyFileNIO(String source, String destination) {
        try {
            Files.copy(
                Paths.get(source), 
                Paths.get(destination), 
                StandardCopyOption.REPLACE_EXISTING
            );
            System.out.println("File copied successfully");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        copyFileStream("source.txt", "destination1.txt");
        copyFileNIO("source.txt", "destination2.txt");
    }
}
```

## Example 3: Serialization

```java
import java.io.*;

class Employee implements Serializable {
    private static final long serialVersionUID = 1L;
    
    private String name;
    private int age;
    private double salary;
    private transient String password;  // Not serialized
    
    public Employee(String name, int age, double salary, String password) {
        this.name = name;
        this.age = age;
        this.salary = salary;
        this.password = password;
    }
    
    @Override
    public String toString() {
        return "Employee{name='" + name + "', age=" + age + 
               ", salary=" + salary + ", password='" + password + "'}";
    }
}

public class SerializationExample {
    // Serialize object to file
    public static void serializeObject(Object obj, String filename) {
        try (ObjectOutputStream oos = new ObjectOutputStream(
                new FileOutputStream(filename))) {
            oos.writeObject(obj);
            System.out.println("Object serialized successfully");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    // Deserialize object from file
    public static Object deserializeObject(String filename) {
        try (ObjectInputStream ois = new ObjectInputStream(
                new FileInputStream(filename))) {
            return ois.readObject();
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
            return null;
        }
    }
    
    public static void main(String[] args) {
        Employee emp = new Employee("Alice", 30, 50000, "secret123");
        
        System.out.println("Original: " + emp);
        
        // Serialize
        serializeObject(emp, "employee.ser");
        
        // Deserialize
        Employee deserializedEmp = (Employee) deserializeObject("employee.ser");
        System.out.println("Deserialized: " + deserializedEmp);
        // Note: password will be null (transient field)
    }
}
```

---

# Stream API Examples

## Example 1: Filter, Map, Collect

```java
import java.util.*;
import java.util.stream.*;

class Employee {
    private String name;
    private int age;
    private double salary;
    private String department;
    
    public Employee(String name, int age, double salary, String department) {
        this.name = name;
        this.age = age;
        this.salary = salary;
        this.department = department;
    }
    
    // Getters
    public String getName() { return name; }
    public int getAge() { return age; }
    public double getSalary() { return salary; }
    public String getDepartment() { return department; }
}

public class StreamExamples {
    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
            new Employee("Alice", 30, 70000, "IT"),
            new Employee("Bob", 25, 50000, "HR"),
            new Employee("Carol", 35, 90000, "IT"),
            new Employee("David", 28, 60000, "Finance"),
            new Employee("Eve", 32, 80000, "IT")
        );
        
        // 1. Filter employees from IT department with salary > 60000
        List<String> itHighEarners = employees.stream()
            .filter(e -> e.getDepartment().equals("IT"))
            .filter(e -> e.getSalary() > 60000)
            .map(Employee::getName)
            .collect(Collectors.toList());
        System.out.println("IT High Earners: " + itHighEarners);
        
        // 2. Average salary
        double avgSalary = employees.stream()
            .mapToDouble(Employee::getSalary)
            .average()
            .orElse(0);
        System.out.println("Average Salary: $" + avgSalary);
        
        // 3. Group by department
        Map<String, List<Employee>> byDept = employees.stream()
            .collect(Collectors.groupingBy(Employee::getDepartment));
        System.out.println("\nEmployees by Department:");
        byDept.forEach((dept, emps) -> {
            System.out.println(dept + ": " + 
                emps.stream().map(Employee::getName).collect(Collectors.joining(", ")));
        });
        
        // 4. Department-wise total salary
        Map<String, Double> deptSalaries = employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.summingDouble(Employee::getSalary)
            ));
        System.out.println("\nDepartment Salaries: " + deptSalaries);
        
        // 5. Oldest employee
        Optional<Employee> oldest = employees.stream()
            .max(Comparator.comparing(Employee::getAge));
        oldest.ifPresent(e -> System.out.println("\nOldest: " + e.getName()));
        
        // 6. Names sorted by salary descending
        List<String> sortedNames = employees.stream()
            .sorted(Comparator.comparing(Employee::getSalary).reversed())
            .map(Employee::getName)
            .collect(Collectors.toList());
        System.out.println("\nSorted by Salary: " + sortedNames);
    }
}
```

## Example 2: FlatMap Example

```java
import java.util.*;
import java.util.stream.*;

public class FlatMapExample {
    public static void main(String[] args) {
        // 1. Flatten list of lists
        List<List<Integer>> numbers = Arrays.asList(
            Arrays.asList(1, 2, 3),
            Arrays.asList(4, 5, 6),
            Arrays.asList(7, 8, 9)
        );
        
        List<Integer> flattened = numbers.stream()
            .flatMap(List::stream)
            .collect(Collectors.toList());
        System.out.println("Flattened: " + flattened);
        
        // 2. Get all unique characters from list of strings
        List<String> words = Arrays.asList("hello", "world", "java");
        
        List<Character> uniqueChars = words.stream()
            .flatMap(word -> word.chars().mapToObj(c -> (char) c))
            .distinct()
            .sorted()
            .collect(Collectors.toList());
        System.out.println("Unique chars: " + uniqueChars);
        
        // 3. Get all phone numbers from list of persons
        class Person {
            String name;
            List<String> phoneNumbers;
            
            Person(String name, List<String> phoneNumbers) {
                this.name = name;
                this.phoneNumbers = phoneNumbers;
            }
        }
        
        List<Person> people = Arrays.asList(
            new Person("Alice", Arrays.asList("123", "456")),
            new Person("Bob", Arrays.asList("789")),
            new Person("Carol", Arrays.asList("111", "222", "333"))
        );
        
        List<String> allPhones = people.stream()
            .flatMap(p -> p.phoneNumbers.stream())
            .collect(Collectors.toList());
        System.out.println("All phones: " + allPhones);
    }
}
```

---

# Design Patterns

## Example 1: Singleton Pattern

```java
// Thread-safe Singleton
public class DatabaseConnection {
    private static volatile DatabaseConnection instance;
    private String connectionString;
    
    private DatabaseConnection() {
        // Private constructor
        this.connectionString = "jdbc:mysql://localhost:3306/mydb";
        System.out.println("Database connection created");
    }
    
    // Double-checked locking
    public static DatabaseConnection getInstance() {
        if (instance == null) {
            synchronized (DatabaseConnection.class) {
                if (instance == null) {
                    instance = new DatabaseConnection();
                }
            }
        }
        return instance;
    }
    
    public void connect() {
        System.out.println("Connected to: " + connectionString);
    }
}

// Usage
public class SingletonDemo {
    public static void main(String[] args) {
        DatabaseConnection db1 = DatabaseConnection.getInstance();
        DatabaseConnection db2 = DatabaseConnection.getInstance();
        
        System.out.println(db1 == db2);  // true - same instance
        db1.connect();
    }
}
```

## Example 2: Factory Pattern

```java
// Product interface
interface Shape {
    void draw();
}

// Concrete products
class Circle implements Shape {
    @Override
    public void draw() {
        System.out.println("Drawing Circle");
    }
}

class Rectangle implements Shape {
    @Override
    public void draw() {
        System.out.println("Drawing Rectangle");
    }
}

class Triangle implements Shape {
    @Override
    public void draw() {
        System.out.println("Drawing Triangle");
    }
}

// Factory
class ShapeFactory {
    public static Shape createShape(String type) {
        return switch (type.toLowerCase()) {
            case "circle" -> new Circle();
            case "rectangle" -> new Rectangle();
            case "triangle" -> new Triangle();
            default -> throw new IllegalArgumentException("Unknown shape: " + type);
        };
    }
}

// Usage
public class FactoryDemo {
    public static void main(String[] args) {
        Shape circle = ShapeFactory.createShape("circle");
        Shape rectangle = ShapeFactory.createShape("rectangle");
        
        circle.draw();
        rectangle.draw();
    }
}
```

## Example 3: Observer Pattern

```java
import java.util.*;

// Observer interface
interface Observer {
    void update(String message);
}

// Subject interface
interface Subject {
    void registerObserver(Observer observer);
    void removeObserver(Observer observer);
    void notifyObservers();
}

// Concrete Subject
class NewsAgency implements Subject {
    private List<Observer> observers = new ArrayList<>();
    private String news;
    
    @Override
    public void registerObserver(Observer observer) {
        observers.add(observer);
    }
    
    @Override
    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }
    
    @Override
    public void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(news);
        }
    }
    
    public void setNews(String news) {
        this.news = news;
        notifyObservers();
    }
}

// Concrete Observer
class NewsChannel implements Observer {
    private String name;
    
    public NewsChannel(String name) {
        this.name = name;
    }
    
    @Override
    public void update(String message) {
        System.out.println(name + " received news: " + message);
    }
}

// Usage
public class ObserverDemo {
    public static void main(String[] args) {
        NewsAgency agency = new NewsAgency();
        
        NewsChannel channel1 = new NewsChannel("CNN");
        NewsChannel channel2 = new NewsChannel("BBC");
        NewsChannel channel3 = new NewsChannel("FOX");
        
        agency.registerObserver(channel1);
        agency.registerObserver(channel2);
        agency.registerObserver(channel3);
        
        agency.setNews("Breaking: Java 21 Released!");
        
        agency.removeObserver(channel2);
        
        agency.setNews("Update: New features announced");
    }
}
```

## Example 4: Builder Pattern

```java
// Product
class Computer {
    // Required parameters
    private String CPU;
    private String RAM;
    
    // Optional parameters
    private String storage;
    private String GPU;
    private boolean hasWifi;
    private boolean hasBluetooth;
    
    private Computer(Builder builder) {
        this.CPU = builder.CPU;
        this.RAM = builder.RAM;
        this.storage = builder.storage;
        this.GPU = builder.GPU;
        this.hasWifi = builder.hasWifi;
        this.hasBluetooth = builder.hasBluetooth;
    }
    
    // Builder class
    public static class Builder {
        // Required parameters
        private String CPU;
        private String RAM;
        
        // Optional parameters - initialized to default values
        private String storage = "256GB SSD";
        private String GPU = "Integrated";
        private boolean hasWifi = false;
        private boolean hasBluetooth = false;
        
        public Builder(String CPU, String RAM) {
            this.CPU = CPU;
            this.RAM = RAM;
        }
        
        public Builder storage(String storage) {
            this.storage = storage;
            return this;
        }
        
        public Builder GPU(String GPU) {
            this.GPU = GPU;
            return this;
        }
        
        public Builder wifi(boolean hasWifi) {
            this.hasWifi = hasWifi;
            return this;
        }
        
        public Builder bluetooth(boolean hasBluetooth) {
            this.hasBluetooth = hasBluetooth;
            return this;
        }
        
        public Computer build() {
            return new Computer(this);
        }
    }
    
    @Override
    public String toString() {
        return "Computer{" +
                "CPU='" + CPU + '\'' +
                ", RAM='" + RAM + '\'' +
                ", storage='" + storage + '\'' +
                ", GPU='" + GPU + '\'' +
                ", hasWifi=" + hasWifi +
                ", hasBluetooth=" + hasBluetooth +
                '}';
    }
}

// Usage
public class BuilderDemo {
    public static void main(String[] args) {
        Computer gamingPC = new Computer.Builder("Intel i9", "32GB")
                .storage("1TB SSD")
                .GPU("RTX 4080")
                .wifi(true)
                .bluetooth(true)
                .build();
        
        Computer officePC = new Computer.Builder("Intel i5", "16GB")
                .wifi(true)
                .build();
        
        System.out.println(gamingPC);
        System.out.println(officePC);
    }
}
```

---

This practical examples guide covers real-world scenarios and common interview problems. Each example demonstrates proper Java coding practices with clear explanations and working code that you can run and modify.

**Key takeaways:**
- String manipulation techniques
- Array and collection operations
- Object-oriented design principles
- File I/O operations
- Stream API for data processing
- Common design patterns
- Production-ready code examples

These examples complement the theoretical concepts in the Complete Guide and provide hands-on practice for Java development.
