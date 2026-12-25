# MongoDB Complete Guide
## Quick Revision - NoSQL Database, CRUD, Aggregation & Indexes

---

## Table of Contents
1. [MongoDB Basics](#mongodb-basics)
2. [CRUD Operations](#crud-operations)
3. [Query Operators](#query-operators)
4. [Update Operators](#update-operators)
5. [Aggregation Pipeline](#aggregation-pipeline)
6. [Indexes](#indexes)
7. [Schema Design](#schema-design)
8. [Relationships](#relationships)
9. [Transactions](#transactions)
10. [Best Practices](#best-practices)

---

# MongoDB Basics

## Document Structure

```
┌─────────────────────────────────────┐
│  DATABASE                           │
│  ├─ Collection (users)              │
│  │  ├─ Document 1                   │
│  │  │  {                            │
│  │  │    _id: ObjectId("..."),      │
│  │  │    name: "Alice",             │
│  │  │    age: 30,                   │
│  │  │    email: "alice@mail.com"    │
│  │  │  }                            │
│  │  ├─ Document 2                   │
│  │  └─ Document 3                   │
│  │                                  │
│  ├─ Collection (products)           │
│  └─ Collection (orders)             │
└─────────────────────────────────────┘
```

**Key Concepts:**
- **Database** - Container for collections
- **Collection** - Group of documents (like a table)
- **Document** - JSON-like object (like a row)
- **Field** - Key-value pair (like a column)

## Basic Commands

```javascript
// Show databases
show dbs

// Switch/Create database
use mydb

// Show collections
show collections

// Get current database
db

// Drop database
db.dropDatabase()

// Create collection
db.createCollection('users')

// Drop collection
db.users.drop()
```

## Data Types

```javascript
{
    _id: ObjectId("507f1f77bcf86cd799439011"),  // ObjectId (auto-generated)
    name: "Alice",                               // String
    age: 30,                                     // Number (Int32/Int64/Double)
    active: true,                                // Boolean
    scores: [85, 90, 78],                       // Array
    address: {                                   // Embedded Document
        city: "NYC",
        zip: "10001"
    },
    registered: ISODate("2024-01-15"),          // Date
    metadata: null,                              // Null
    tags: ["premium", "verified"]                // Array of Strings
}
```

---

# CRUD Operations

## Create (Insert)

```javascript
// Insert one document
db.users.insertOne({
    name: "Alice",
    age: 30,
    email: "alice@example.com"
});

// Insert many documents
db.users.insertMany([
    { name: "Bob", age: 25, email: "bob@example.com" },
    { name: "Carol", age: 35, email: "carol@example.com" }
]);

// Result
{
    acknowledged: true,
    insertedId: ObjectId("...")
}
```

## Read (Find)

```javascript
// Find all documents
db.users.find()

// Find with filter
db.users.find({ age: 30 })

// Find one document
db.users.findOne({ name: "Alice" })

// Pretty print
db.users.find().pretty()

// Count documents
db.users.countDocuments({ age: { $gt: 25 } })

// Limit results
db.users.find().limit(5)

// Skip documents (pagination)
db.users.find().skip(10).limit(5)

// Sort (1 = ascending, -1 = descending)
db.users.find().sort({ age: -1 })

// Select specific fields (projection)
db.users.find({}, { name: 1, email: 1, _id: 0 })
// Returns only name and email, excludes _id
```

## Update

```javascript
// Update one document
db.users.updateOne(
    { name: "Alice" },           // Filter
    { $set: { age: 31 } }        // Update
);

// Update many documents
db.users.updateMany(
    { age: { $lt: 25 } },
    { $set: { status: "young" } }
);

// Replace entire document
db.users.replaceOne(
    { name: "Alice" },
    { name: "Alice", age: 32, email: "newemail@example.com" }
);

// Upsert (update or insert if not exists)
db.users.updateOne(
    { name: "David" },
    { $set: { age: 28 } },
    { upsert: true }
);

// Result
{
    acknowledged: true,
    matchedCount: 1,
    modifiedCount: 1
}
```

## Delete

```javascript
// Delete one document
db.users.deleteOne({ name: "Alice" })

// Delete many documents
db.users.deleteMany({ age: { $lt: 18 } })

// Delete all documents in collection
db.users.deleteMany({})

// Result
{
    acknowledged: true,
    deletedCount: 1
}
```

---

# Query Operators

## Comparison Operators

```javascript
// $eq - Equal
db.users.find({ age: { $eq: 30 } })
// Same as: db.users.find({ age: 30 })

// $ne - Not equal
db.users.find({ status: { $ne: "inactive" } })

// $gt, $gte - Greater than, Greater than or equal
db.users.find({ age: { $gt: 25 } })
db.users.find({ age: { $gte: 25 } })

// $lt, $lte - Less than, Less than or equal
db.users.find({ age: { $lt: 30 } })
db.users.find({ age: { $lte: 30 } })

// $in - In array
db.users.find({ status: { $in: ["active", "pending"] } })

// $nin - Not in array
db.users.find({ status: { $nin: ["banned", "deleted"] } })
```

## Logical Operators

```javascript
// $and - All conditions must be true
db.users.find({
    $and: [
        { age: { $gte: 25 } },
        { age: { $lte: 35 } }
    ]
})
// Simplified: db.users.find({ age: { $gte: 25, $lte: 35 } })

// $or - At least one condition must be true
db.users.find({
    $or: [
        { age: { $lt: 20 } },
        { age: { $gt: 60 } }
    ]
})

// $not - Negates the condition
db.users.find({ age: { $not: { $gt: 30 } } })

// $nor - None of the conditions are true
db.users.find({
    $nor: [
        { status: "inactive" },
        { verified: false }
    ]
})
```

## Element Operators

```javascript
// $exists - Field exists
db.users.find({ email: { $exists: true } })

// $type - Field is of specific type
db.users.find({ age: { $type: "number" } })
db.users.find({ age: { $type: "string" } })
```

## Array Operators

```javascript
// $all - Array contains all specified elements
db.products.find({ tags: { $all: ["electronics", "sale"] } })

// $elemMatch - Array element matches all conditions
db.students.find({
    scores: { $elemMatch: { $gte: 80, $lt: 90 } }
})

// $size - Array has specific size
db.products.find({ tags: { $size: 3 } })

// Query array element by index
db.products.find({ "tags.0": "electronics" })
```

## Text Search

```javascript
// Create text index first
db.articles.createIndex({ title: "text", content: "text" })

// Search
db.articles.find({ $text: { $search: "mongodb tutorial" } })

// Search with phrase
db.articles.find({ $text: { $search: "\"exact phrase\"" } })
```

## Regular Expressions

```javascript
// Find names starting with 'A'
db.users.find({ name: /^A/ })

// Find emails ending with '.com'
db.users.find({ email: /\.com$/ })

// Case insensitive
db.users.find({ name: /alice/i })

// Using $regex
db.users.find({ name: { $regex: "^A", $options: "i" } })
```

---

# Update Operators

## Field Update Operators

```javascript
// $set - Set field value
db.users.updateOne(
    { name: "Alice" },
    { $set: { age: 31, city: "NYC" } }
)

// $unset - Remove field
db.users.updateOne(
    { name: "Alice" },
    { $unset: { tempField: "" } }
)

// $inc - Increment/Decrement value
db.products.updateOne(
    { _id: 1 },
    { $inc: { stock: -1, sold: 1 } }  // Decrease stock, increase sold
)

// $mul - Multiply value
db.products.updateOne(
    { _id: 1 },
    { $mul: { price: 1.1 } }  // Increase price by 10%
)

// $rename - Rename field
db.users.updateMany(
    {},
    { $rename: { "name": "fullName" } }
)

// $min - Update if new value is less
db.users.updateOne(
    { _id: 1 },
    { $min: { lowestScore: 75 } }
)

// $max - Update if new value is greater
db.users.updateOne(
    { _id: 1 },
    { $max: { highestScore: 95 } }
)

// $currentDate - Set to current date
db.users.updateOne(
    { _id: 1 },
    { $currentDate: { lastModified: true } }
)
```

## Array Update Operators

```javascript
// $push - Add element to array
db.users.updateOne(
    { name: "Alice" },
    { $push: { hobbies: "reading" } }
)

// $push with $each - Add multiple elements
db.users.updateOne(
    { name: "Alice" },
    { $push: { hobbies: { $each: ["coding", "gaming"] } } }
)

// $addToSet - Add if not exists
db.users.updateOne(
    { name: "Alice" },
    { $addToSet: { tags: "premium" } }
)

// $pop - Remove first (-1) or last (1) element
db.users.updateOne(
    { name: "Alice" },
    { $pop: { hobbies: 1 } }  // Remove last
)

// $pull - Remove all matching elements
db.users.updateOne(
    { name: "Alice" },
    { $pull: { hobbies: "gaming" } }
)

// $pullAll - Remove multiple specified elements
db.users.updateOne(
    { name: "Alice" },
    { $pullAll: { hobbies: ["gaming", "reading"] } }
)

// Update array element by position
db.users.updateOne(
    { name: "Alice" },
    { $set: { "scores.0": 100 } }  // Update first element
)

// Update array element using $ (positional operator)
db.users.updateOne(
    { name: "Alice", "scores": 85 },
    { $set: { "scores.$": 90 } }  // Update matched element
)

// Update all array elements using $[]
db.users.updateOne(
    { name: "Alice" },
    { $inc: { "scores.$[]": 5 } }  // Add 5 to all scores
)
```

---

# Aggregation Pipeline

## Pipeline Structure

```
┌────────────────────────────────────────┐
│       AGGREGATION PIPELINE             │
├────────────────────────────────────────┤
│    Documents                           │
│       ↓                                │
│  ┌──────────────┐                      │
│  │  $match      │  Filter documents    │
│  └──────┬───────┘                      │
│         ↓                              │
│  ┌──────────────┐                      │
│  │  $group      │  Group & aggregate   │
│  └──────┬───────┘                      │
│         ↓                              │
│  ┌──────────────┐                      │
│  │  $sort       │  Sort results        │
│  └──────┬───────┘                      │
│         ↓                              │
│  ┌──────────────┐                      │
│  │  $project    │  Select fields       │
│  └──────┬───────┘                      │
│         ↓                              │
│       Result                           │
└────────────────────────────────────────┘
```

## Common Stages

```javascript
// $match - Filter documents (like find)
db.orders.aggregate([
    { $match: { status: "completed" } }
])

// $project - Select/transform fields
db.users.aggregate([
    {
        $project: {
            name: 1,
            email: 1,
            fullYear: { $year: "$registered" }
        }
    }
])

// $group - Group documents
db.orders.aggregate([
    {
        $group: {
            _id: "$customerId",           // Group by customerId
            totalSpent: { $sum: "$amount" },
            orderCount: { $sum: 1 },
            avgAmount: { $avg: "$amount" }
        }
    }
])

// $sort - Sort documents (1 = asc, -1 = desc)
db.products.aggregate([
    { $sort: { price: -1 } }
])

// $limit - Limit number of documents
db.products.aggregate([
    { $limit: 10 }
])

// $skip - Skip documents
db.products.aggregate([
    { $skip: 20 }
])

// $lookup - Join collections (like SQL JOIN)
db.orders.aggregate([
    {
        $lookup: {
            from: "users",              // Collection to join
            localField: "userId",       // Field in orders
            foreignField: "_id",        // Field in users
            as: "userDetails"           // Output array
        }
    }
])

// $unwind - Deconstruct array
db.products.aggregate([
    { $unwind: "$tags" }  // One document per tag
])

// $addFields - Add new fields
db.users.aggregate([
    {
        $addFields: {
            fullName: { $concat: ["$firstName", " ", "$lastName"] }
        }
    }
])

// $count - Count documents
db.users.aggregate([
    { $match: { age: { $gte: 18 } } },
    { $count: "adults" }
])
```

## Aggregation Operators

```javascript
// Arithmetic
{ $add: ["$price", "$tax"] }
{ $subtract: ["$total", "$discount"] }
{ $multiply: ["$quantity", "$price"] }
{ $divide: ["$total", "$quantity"] }

// Comparison
{ $eq: ["$status", "active"] }
{ $gt: ["$age", 18] }
{ $cond: [{ $gte: ["$score", 60] }, "Pass", "Fail"] }

// String
{ $concat: ["$firstName", " ", "$lastName"] }
{ $toUpper: "$name" }
{ $toLower: "$email" }
{ $substr: ["$phone", 0, 3] }

// Date
{ $year: "$createdAt" }
{ $month: "$createdAt" }
{ $dayOfMonth: "$createdAt" }
{ $dateToString: { format: "%Y-%m-%d", date: "$createdAt" } }

// Array
{ $size: "$tags" }
{ $arrayElemAt: ["$scores", 0] }  // First element
{ $filter: {
    input: "$scores",
    as: "score",
    cond: { $gte: ["$$score", 80] }
}}
```

## Practical Examples

```javascript
// Example 1: Total sales by category
db.orders.aggregate([
    { $match: { status: "completed" } },
    { $group: {
        _id: "$category",
        totalSales: { $sum: "$amount" },
        count: { $sum: 1 }
    }},
    { $sort: { totalSales: -1 } }
])

// Example 2: Average score by student
db.grades.aggregate([
    { $unwind: "$scores" },
    { $group: {
        _id: "$studentId",
        avgScore: { $avg: "$scores" }
    }},
    { $sort: { avgScore: -1 } },
    { $limit: 10 }
])

// Example 3: Join orders with users
db.orders.aggregate([
    {
        $lookup: {
            from: "users",
            localField: "userId",
            foreignField: "_id",
            as: "user"
        }
    },
    { $unwind: "$user" },
    {
        $project: {
            orderId: "$_id",
            amount: 1,
            userName: "$user.name",
            userEmail: "$user.email"
        }
    }
])
```

---

# Indexes

## Index Types

```javascript
// Create single field index
db.users.createIndex({ email: 1 })  // 1 = ascending, -1 = descending

// Create compound index
db.users.createIndex({ lastName: 1, firstName: 1 })

// Create unique index
db.users.createIndex({ email: 1 }, { unique: true })

// Create text index
db.articles.createIndex({ title: "text", content: "text" })

// Create TTL index (auto-delete after time)
db.sessions.createIndex(
    { createdAt: 1 },
    { expireAfterSeconds: 3600 }  // Delete after 1 hour
)

// View indexes
db.users.getIndexes()

// Drop index
db.users.dropIndex("email_1")

// Drop all indexes except _id
db.users.dropIndexes()
```

## Index Performance

```javascript
// Explain query (see if index is used)
db.users.find({ email: "alice@example.com" }).explain("executionStats")

// Output shows:
// - executionTimeMillis
// - totalDocsExamined
// - indexName (if used)
```

**When to Use Indexes:**
- ✅ Frequently queried fields
- ✅ Fields used in sorting
- ✅ Unique constraints
- ❌ Small collections (overhead not worth it)
- ❌ Fields with low cardinality (few unique values)
- ❌ Write-heavy collections (indexes slow writes)

---

# Schema Design

## Embedding vs Referencing

### Embedding (Denormalized)

```javascript
// Good for: One-to-few, data accessed together
{
    _id: 1,
    name: "Alice",
    address: {
        street: "123 Main St",
        city: "NYC",
        zip: "10001"
    },
    orders: [
        { orderId: 101, amount: 50 },
        { orderId: 102, amount: 75 }
    ]
}
```

**Pros:** Fast reads, single query  
**Cons:** Document size limit (16MB), data duplication

### Referencing (Normalized)

```javascript
// Users collection
{
    _id: 1,
    name: "Alice",
    email: "alice@example.com"
}

// Orders collection
{
    _id: 101,
    userId: 1,  // Reference
    amount: 50,
    date: ISODate("2024-01-15")
}
```

**Pros:** No duplication, flexible  
**Cons:** Multiple queries, slower reads

## Design Patterns

### One-to-Many (Embedding)
```javascript
// Blog post with comments (few comments)
{
    _id: 1,
    title: "MongoDB Guide",
    comments: [
        { author: "Alice", text: "Great post!" },
        { author: "Bob", text: "Very helpful" }
    ]
}
```

### One-to-Many (Referencing)
```javascript
// User with orders (many orders)
// User
{ _id: 1, name: "Alice" }

// Orders (separate collection)
{ _id: 101, userId: 1, amount: 50 }
{ _id: 102, userId: 1, amount: 75 }
```

### Many-to-Many
```javascript
// Students and Courses
// Students
{
    _id: 1,
    name: "Alice",
    courseIds: [101, 102, 103]  // Array of references
}

// Courses
{
    _id: 101,
    name: "MongoDB 101",
    studentIds: [1, 2, 3]  // Array of references
}
```

---

# Relationships

## $lookup (JOIN)

```javascript
// One-to-One
db.users.aggregate([
    {
        $lookup: {
            from: "profiles",
            localField: "_id",
            foreignField: "userId",
            as: "profile"
        }
    },
    { $unwind: "$profile" }  // Convert array to object
])

// One-to-Many
db.users.aggregate([
    {
        $lookup: {
            from: "orders",
            localField: "_id",
            foreignField: "userId",
            as: "orders"
        }
    }
])

// Many-to-Many with pipeline
db.students.aggregate([
    {
        $lookup: {
            from: "courses",
            let: { studentCourses: "$courseIds" },
            pipeline: [
                { $match: { $expr: { $in: ["$_id", "$$studentCourses"] } } }
            ],
            as: "enrolledCourses"
        }
    }
])
```

---

# Transactions

```javascript
// Start session
const session = db.getMongo().startSession()

// Start transaction
session.startTransaction()

try {
    const usersCol = session.getDatabase("mydb").users
    const ordersCol = session.getDatabase("mydb").orders
    
    // Operations within transaction
    usersCol.updateOne(
        { _id: 1 },
        { $inc: { balance: -100 } },
        { session }
    )
    
    ordersCol.insertOne(
        { userId: 1, amount: 100, status: "pending" },
        { session }
    )
    
    // Commit transaction
    session.commitTransaction()
    print("Transaction committed")
    
} catch (error) {
    // Abort on error
    session.abortTransaction()
    print("Transaction aborted: " + error)
} finally {
    session.endSession()
}
```

---

# Best Practices

## Schema Design
- ✅ Embed data accessed together (one query)
- ✅ Reference data accessed separately
- ✅ Consider read/write patterns
- ✅ Keep documents under 16MB
- ❌ Don't normalize everything (not SQL!)

## Queries
- ✅ Create indexes on frequently queried fields
- ✅ Use projection to limit returned fields
- ✅ Use aggregation for complex queries
- ✅ Avoid $where and $regex when possible
- ❌ Don't scan entire collections

## Performance
- ✅ Monitor slow queries
- ✅ Use explain() to analyze queries
- ✅ Use covered queries (index-only)
- ✅ Limit result size with pagination
- ❌ Don't create too many indexes (slows writes)

## Security
- ✅ Enable authentication
- ✅ Use role-based access control
- ✅ Encrypt sensitive data
- ✅ Use TLS/SSL for connections
- ❌ Don't expose MongoDB to public internet

---

## Quick Command Reference

```javascript
// Database
use dbName              // Switch database
show dbs               // List databases
db.dropDatabase()      // Delete database

// Collection
show collections       // List collections
db.createCollection()  // Create collection
db.collection.drop()   // Delete collection

// CRUD
insertOne/Many()       // Create
find/findOne()         // Read
updateOne/Many()       // Update
deleteOne/Many()       // Delete

// Aggregation
aggregate([])          // Run pipeline
$match, $group         // Pipeline stages
$sum, $avg            // Aggregation operators

// Indexes
createIndex()          // Create index
getIndexes()          // View indexes
dropIndex()           // Delete index

// Utilities
countDocuments()      // Count documents
distinct()            // Get unique values
explain()             // Query analysis
```

---

**Key Takeaways:**
- ✅ MongoDB is document-based NoSQL database
- ✅ Documents stored as BSON (Binary JSON)
- ✅ Flexible schema (no strict structure)
- ✅ Aggregation pipeline for complex queries
- ✅ Indexes crucial for performance
- ✅ Embedding vs Referencing depends on use case
- ✅ Horizontal scaling with sharding
- ✅ Replication for high availability
