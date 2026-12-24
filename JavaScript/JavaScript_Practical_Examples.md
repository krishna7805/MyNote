# JavaScript Practical Examples
## Common Interview Problems & Real-World Code

---

## Table of Contents
1. [Array Problems](#array-problems)
2. [String Problems](#string-problems)
3. [Object Problems](#object-problems)
4. [Async Examples](#async-examples)
5. [DOM Examples](#dom-examples)
6. [Practical Utilities](#practical-utilities)

---

# Array Problems

## 1. Remove Duplicates

```javascript
// Method 1: Using Set
const removeDuplicates = arr => [...new Set(arr)];
console.log(removeDuplicates([1, 2, 2, 3, 4, 4, 5]));  // [1, 2, 3, 4, 5]

// Method 2: Using filter
const unique = arr => arr.filter((item, index) => arr.indexOf(item) === index);
```

## 2. Flatten Nested Array

```javascript
// Method 1: Using flat()
const nested = [1, [2, 3], [4, [5, 6]]];
console.log(nested.flat());     // [1, 2, 3, 4, [5, 6]]
console.log(nested.flat(2));    // [1, 2, 3, 4, 5, 6]
console.log(nested.flat(Infinity)); // Flatten all levels

// Method 2: Recursive
function flattenArray(arr) {
    return arr.reduce((acc, item) => 
        Array.isArray(item) ? acc.concat(flattenArray(item)) : acc.concat(item), 
    []);
}
```

## 3. Chunk Array

```javascript
function chunk(arr, size) {
    const result = [];
    for (let i = 0; i < arr.length; i += size) {
        result.push(arr.slice(i, i + size));
    }
    return result;
}
console.log(chunk([1, 2, 3, 4, 5, 6, 7], 3));  // [[1,2,3], [4,5,6], [7]]
```

## 4. Find Max/Min

```javascript
const numbers = [5, 2, 9, 1, 7];
const max = Math.max(...numbers);  // 9
const min = Math.min(...numbers);  // 1
```

---

# String Problems

## 1. Reverse String

```javascript
const reverse = str => str.split('').reverse().join('');
console.log(reverse("hello"));  // "olleh"
```

## 2. Palindrome Check

```javascript
const isPalindrome = str => {
    const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
    return cleaned === cleaned.split('').reverse().join('');
};
console.log(isPalindrome("A man, a plan, a canal: Panama"));  // true
```

## 3. Count Vowels

```javascript
const countVowels = str => (str.match(/[aeiou]/gi) || []).length;
console.log(countVowels("hello world"));  // 3
```

## 4. Title Case

```javascript
const titleCase = str => str
    .split(' ')
    .map(word => word[0].toUpperCase() + word.slice(1).toLowerCase())
    .join(' ');
console.log(titleCase("hello world"));  // "Hello World"
```

---

# Object Problems

## 1. Deep Clone

```javascript
// Using JSON (limitations: no functions, dates, undefined)
const deepClone1 = obj => JSON.parse(JSON.stringify(obj));

// Using structuredClone (modern browsers)
const deepClone2 = obj => structuredClone(obj);

// Manual recursive
function deepClone(obj) {
    if (obj === null || typeof obj !== 'object') return obj;
    if (obj instanceof Date) return new Date(obj);
    if (obj instanceof Array) return obj.map(item => deepClone(item));
    
    const cloned = {};
    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            cloned[key] = deepClone(obj[key]);
        }
    }
    return cloned;
}
```

## 2. Merge Objects

```javascript
const obj1 = { a: 1, b: 2 };
const obj2 = { b: 3, c: 4 };

// Spread (shallow)
const merged1 = { ...obj1, ...obj2 };  // { a: 1, b: 3, c: 4 }

// Object.assign (shallow)
const merged2 = Object.assign({}, obj1, obj2);
```

## 3. Group By Property

```javascript
const users = [
    { name: 'Alice', age: 30 },
    { name: 'Bob', age: 25 },
    { name: 'Carol', age: 30 }
];

const groupBy = (arr, key) => arr.reduce((acc, obj) => {
    const keyValue = obj[key];
    (acc[keyValue] = acc[keyValue] || []).push(obj);
    return acc;
}, {});

console.log(groupBy(users, 'age'));
// { 25: [{Bob}], 30: [{Alice}, {Carol}] }
```

---

# Async Examples

## 1. Sequential vs Parallel

```javascript
async function sequential() {
    const result1 = await fetch('/api/1');
    const result2 = await fetch('/api/2');  // Waits for result1
    return [result1, result2];
}

async function parallel() {
    const [result1, result2] = await Promise.all([
        fetch('/api/1'),
        fetch('/api/2')  // Runs simultaneously
    ]);
    return [result1, result2];
}
```

## 2. Retry Logic

```javascript
async function fetchWithRetry(url, retries = 3) {
    for (let i = 0; i < retries; i++) {
        try {
            const response = await fetch(url);
            return await response.json();
        } catch (error) {
            if (i === retries - 1) throw error;
            await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
        }
    }
}
```

## 3. Timeout Promise

```javascript
function timeout(promise, ms) {
    return Promise.race([
        promise,
        new Promise((_, reject) => 
            setTimeout(() => reject(new Error('Timeout')), ms)
        )
    ]);
}

// Usage
timeout(fetch('/api/data'), 5000)
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

---

# DOM Examples

## 1. Create Element with Attributes

```javascript
function createElement(tag, attrs = {}, children = []) {
    const element = document.createElement(tag);
    
    Object.keys(attrs).forEach(key => {
        if (key === 'className') {
            element.className = attrs[key];
        } else if (key.startsWith('data-')) {
            element.setAttribute(key, attrs[key]);
        } else {
            element[key] = attrs[key];
        }
    });
    
    children.forEach(child => {
        if (typeof child === 'string') {
            element.appendChild(document.createTextNode(child));
        } else {
            element.appendChild(child);
        }
    });
    
    return element;
}

// Usage
const div = createElement('div', { className: 'container', id: 'main' }, [
    createElement('h1', {}, ['Hello']),
    createElement('p', {}, ['World'])
]);
```

## 2. Local Storage Helper

```javascript
const storage = {
    set(key, value) {
        localStorage.setItem(key, JSON.stringify(value));
    },
    get(key) {
        const item = localStorage.getItem(key);
        return item ? JSON.parse(item) : null;
    },
    remove(key) {
        localStorage.removeItem(key);
    },
    clear() {
        localStorage.clear();
    }
};
```

## 3. Form Validation

```javascript
function validateForm(formId) {
    const form = document.getElementById(formId);
    const inputs = form.querySelectorAll('input[required]');
    
    inputs.forEach(input => {
        input.addEventListener('blur', () => {
            if (!input.value.trim()) {
                input.classList.add('error');
            } else {
                input.classList.remove('error');
            }
        });
    });
    
    form.addEventListener('submit', (e) => {
        e.preventDefault();
        const formData = new FormData(form);
        const data = Object.fromEntries(formData);
        console.log(data);
    });
}
```

---

# Practical Utilities

## 1. Debounce & Throttle

```javascript
// Debounce: Execute after delay since last call
function debounce(func, delay) {
    let timeout;
    return function(...args) {
        clearTimeout(timeout);
        timeout = setTimeout(() => func.apply(this, args), delay);
    };
}

// Throttle: Execute at most once per interval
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
```

## 2. Random Utilities

```javascript
// Random number between min and max
const random = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;

// Random element from array
const randomElement = arr => arr[Math.floor(Math.random() * arr.length)];

// Shuffle array
const shuffle = arr => arr.sort(() => Math.random() - 0.5);
```

## 3. Date Formatting

```javascript
function formatDate(date, format = 'YYYY-MM-DD') {
    const d = new Date(date);
    const year = d.getFullYear();
    const month = String(d.getMonth() + 1).padStart(2, '0');
    const day = String(d.getDate()).padStart(2, '0');
    
    return format
        .replace('YYYY', year)
        .replace('MM', month)
        .replace('DD', day);
}
console.log(formatDate(new Date()));  // "2026-12-24"
```

## 4. Currency Formatter

```javascript
const formatCurrency = (amount, currency = 'USD') => {
    return new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency
    }).format(amount);
};
console.log(formatCurrency(1234.56));  // "$1,234.56"
```

---

**Common Gotchas:**
- `==` vs `===` - Always use `===`
- Array methods don't modify original (except `sort`, `splice`, `reverse`)
- `this` binding in arrow functions
- Async/await error handling (use try-catch)
- Event listeners memory leaks (remove when done)
