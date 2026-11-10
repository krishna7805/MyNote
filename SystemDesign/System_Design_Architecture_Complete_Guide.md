# System Design & Architecture - Complete Guide
## Comprehensive Reference for Building Scalable Systems

---

## Table of Contents
1. [Fundamentals](#fundamentals)
2. [Scalability Principles](#scalability-principles)
3. [System Architecture Patterns](#system-architecture-patterns)
4. [Database Design & Scaling](#database-design--scaling)
5. [Caching Strategies](#caching-strategies)
6. [Message Queues & Async Processing](#message-queues--async-processing)
7. [Microservices Architecture](#microservices-architecture)
8. [API Design & Rate Limiting](#api-design--rate-limiting)
9. [Monitoring & Observability](#monitoring--observability)
10. [Disaster Recovery & High Availability](#disaster-recovery--high-availability)

---

# Fundamentals

## What is System Design?

System design is the process of planning and architecting a system that meets specific requirements while considering:

- **Scalability** — Handle growing users and data
- **Performance** — Fast response times
- **Reliability** — System stays up and works correctly
- **Maintainability** — Easy to understand and modify
- **Cost efficiency** — Reasonable infrastructure expenses
- **Security** — Protect user data and prevent attacks

## Key System Design Questions

When designing a system, always ask:

1. **Functional Requirements** — What should the system do?
   - What are the core features?
   - What user actions are supported?
   - What data is stored?

2. **Non-Functional Requirements** — How well should it work?
   - How many users? (concurrency)
   - How much data? (storage)
   - What latency is acceptable? (response time)
   - What availability? (uptime %)
   - What consistency model? (strong/eventual)

3. **Scale & Capacity**
   - Daily Active Users (DAU)
   - Read/Write ratio
   - Data growth rate
   - Peak traffic patterns

## Scalability Metrics

### Latency vs Throughput

**Latency**: Time for one request to complete

```
Good latency:
API response: < 200ms
Database query: < 50ms
Cache lookup: < 5ms

Bad latency:
API response: > 1000ms
Database query: > 500ms
```

**Throughput**: Requests processed per unit time

```
Good throughput:
Web server: 10,000 requests/second
Database: 1,000 queries/second
Cache: 100,000 operations/second

Bad throughput:
Web server: 100 requests/second
Database: 50 queries/second
```

### Availability

```
99% uptime = 3.65 days/year downtime
99.9% uptime = 8.76 hours/year downtime (Three nines)
99.99% uptime = 52.6 minutes/year downtime (Four nines)
99.999% uptime = 5.26 minutes/year downtime (Five nines)
```

## CAP Theorem

Any distributed system can have at most **two** of three properties:

```
    ┌─────────────────────────────┐
    │      C - Consistency        │
    │  (All nodes see same data)  │
    └──────────────┬──────────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
    ┌───▼───┐           ┌────▼────┐
    │  CP   │           │  AP     │
    │System │           │System   │
    └───┬───┘           └────┬────┘
        │                    │
        │         ┌──────────┴──────────┐
        │         │                     │
    ┌───▼─────────▼──┐         ┌────────▼───┐
    │ A - Availability│         │ P - Partition│
    │(System always up)         │(Network works)
    └──────────────────┘        └──────────────┘
```

**Choose based on requirements:**

- **CP (Consistency + Partition tolerance)** — Banks, payment systems
  - Prioritizes data correctness
  - May refuse requests during partition
  - Example: Traditional databases with transactions

- **AP (Availability + Partition tolerance)** — Social media, caches
  - Prioritizes uptime
  - May return stale data during partition
  - Example: NoSQL databases, caches

- **CA (Consistency + Availability)** — Single node systems
  - Can't really have partition tolerance in distributed system
  - Example: Single server with no redundancy

## Consistency Models

### Strong Consistency
All reads see latest write

```
Write: user.age = 30
Read: user.age = 30 ✓ (immediate)

Pros: Data always correct
Cons: Slower, higher latency
```

### Eventual Consistency
Reads eventually see latest write (after propagation)

```
Write: user.age = 30 (written to master)
Replica 1: ... (replicating)
Read from Replica 1: user.age = 29 (might be stale)
After 100ms:
Read from Replica 1: user.age = 30 ✓ (now updated)

Pros: Fast, highly available
Cons: May return stale data temporarily
```

### Causal Consistency
Causally related operations appear in order

```
User A writes: "Hello"
User B sees write and replies: "Hi there"
User C sees both: "Hello" → "Hi there"
(Not: "Hi there" → "Hello")
```

---

# Scalability Principles

## Vertical Scaling (Scale Up)

Adding more resources to single machine:

```
┌─────────────┐      ┌──────────────┐
│ Old Server  │      │ New Server   │
│ 2 CPU cores │  →   │ 8 CPU cores  │
│ 8 GB RAM    │      │ 64 GB RAM    │
└─────────────┘      └──────────────┘
```

**Pros:**
- Simple to implement
- No architectural changes
- No data migration needed

**Cons:**
- Limited by hardware ceiling
- Single point of failure
- Downtime during upgrade
- Expensive at large scale

## Horizontal Scaling (Scale Out)

Adding more machines:

```
                 Load Balancer
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
    Server 1    Server 2    Server 3
    (CPU: 2)    (CPU: 2)    (CPU: 2)
```

**Pros:**
- Unlimited scalability
- Better fault tolerance
- Cost effective
- Distributed load

**Cons:**
- Complex architecture
- Data consistency challenges
- Operational complexity
- Network overhead

## Load Balancing

Distributing requests across servers:

```
              Load Balancer
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
    Server 1   Server 2   Server 3
    (40%)      (30%)      (30%)
```

**Strategies:**

1. **Round Robin** — Distribute sequentially
   ```
   Request 1 → Server 1
   Request 2 → Server 2
   Request 3 → Server 3
   Request 4 → Server 1
   ```

2. **Least Connections** — Send to least busy server
   ```
   Server 1: 100 connections
   Server 2: 50 connections ← Next request goes here
   Server 3: 75 connections
   ```

3. **Weighted Round Robin** — Distribute based on capacity
   ```
   Server 1 (2 CPU): 40% of traffic
   Server 2 (4 CPU): 60% of traffic
   ```

4. **IP Hash** — Same IP always goes to same server
   ```
   Hash(Client IP) % num_servers = server_index
   Guarantees same server for session affinity
   ```

5. **Least Response Time** — Send to fastest server
   ```
   Server 1: avg response 50ms
   Server 2: avg response 200ms ← Send to Server 1
   Server 3: avg response 100ms
   ```

## Stateless vs Stateful Services

### Stateless Services

No server-side state about clients:

```
Request 1 (with token):
├─ Server 1 processes
├─ Validates token (self-contained)
└─ Returns response

Request 2 (with token):
├─ Server 2 processes (can be different server!)
├─ Validates token
└─ Returns response

Advantage: Any server can handle any request
```

### Stateful Services

Server maintains client state:

```
Request 1:
├─ Server 1 processes
├─ Stores session data in memory
└─ Returns response

Request 2:
├─ MUST go back to Server 1
├─ Retrieves session from memory
└─ Returns response

Issue: Session lost if Server 1 dies
Solution: Use session store (Redis) instead
```

**Stateless is better for scalability!**

---

# System Architecture Patterns

## Monolithic Architecture

All code in single codebase and process:

```
┌─────────────────────────────────────┐
│        Single Monolithic App        │
├─────────────────────────────────────┤
│  User Service                       │
│  Product Service                    │
│  Order Service                      │
│  Payment Service                    │
│  Notification Service               │
└──────────────┬──────────────────────┘
               │
         Single Database
```

**Pros:**
- Simple to build initially
- Easy to deploy (single unit)
- Good for small teams
- Better performance (no network calls)

**Cons:**
- Hard to scale specific parts
- Tight coupling
- One bug crashes everything
- Technology locked in
- Difficult large codebases

## Microservices Architecture

Separate services for each business domain:

```
API Gateway
    │
    ├─────► User Service  ◄─► User DB
    │
    ├─────► Product Service ◄─► Product DB
    │
    ├─────► Order Service ◄─► Order DB
    │
    ├─────► Payment Service ◄─► Payment DB
    │
    └─────► Notification Service ◄─► Message Queue
```

**Pros:**
- Independent scaling
- Technology flexibility (different languages)
- Fault isolation
- Independent deployment
- Easier to understand (single domain)

**Cons:**
- Network latency
- Data consistency challenges
- Operational complexity
- Debugging distributed systems
- Need DevOps expertise

## Lambda/Serverless Architecture

Event-driven, no servers to manage:

```
Event (User signup)
    │
    ├─► Lambda (Validate) ◄─► Auth Service
    │
    ├─► Lambda (Create User) ◄─► Database
    │
    └─► Lambda (Send Email) ◄─► Email Service
    
All handled by cloud provider (AWS Lambda, Google Cloud Functions)
```

**Pros:**
- No server management
- Auto-scaling
- Pay per execution
- Fast deployment

**Cons:**
- Vendor lock-in
- Cold start latency
- Limited execution time
- Debugging harder
- Cost unpredictable at scale

## Layered Architecture (N-Tier)

Organized by technical function:

```
┌──────────────────────────────┐
│     Presentation Layer       │ (UI, Controllers)
├──────────────────────────────┤
│      Application Layer       │ (Services, Business Logic)
├──────────────────────────────┤
│      Persistence Layer       │ (Repositories, DAO)
├──────────────────────────────┤
│      Database Layer          │ (Database)
└──────────────────────────────┘
```

**Pros:**
- Clear separation of concerns
- Easy to test each layer
- Good for traditional apps

**Cons:**
- Tight vertical coupling
- Hard to scale specific functions
- Can become monolithic

## Event-Driven Architecture

Services communicate via events:

```
Order Service publishes: "OrderCreated"
    │
    ├─► Payment Service listens, processes payment
    │
    ├─► Notification Service listens, sends email
    │
    └─► Inventory Service listens, reserves stock

All via Message Broker (RabbitMQ, Kafka, etc.)
```

**Pros:**
- Loose coupling
- Asynchronous processing
- Scalable
- Flexible

**Cons:**
- Complex to understand flow
- Debugging harder
- Ordering issues possible
- Duplicate event handling needed

---

# Database Design & Scaling

## Database Selection

### SQL (Relational) Databases
Use for: Strong consistency, transactions, complex queries

```
Properties:
- ACID transactions
- Strong schema
- Complex JOINs
- Consistent data

Examples: PostgreSQL, MySQL, Oracle

When to use:
✓ Financial systems (need transactions)
✓ Complex relationships
✓ Structured data
✓ Strong consistency required
```

### NoSQL Databases
Use for: High throughput, flexible schema, horizontal scaling

#### Document Databases
```
Collection: users
{
  _id: ObjectId("..."),
  name: "John",
  email: "john@example.com",
  addresses: [
    { street: "123 Main", city: "NYC" }
  ]
}

Examples: MongoDB, CouchDB
Use: Flexible schema, nested data
```

#### Key-Value Databases
```
Key: user:123
Value: { name: "John", email: "john@example.com" }

Examples: Redis, Memcached
Use: Cache, sessions, leaderboards
```

#### Column-Family Databases
```
RowKey: user:123
Columns:
  - profile:name = "John"
  - profile:email = "john@example.com"
  - stats:loginCount = 42

Examples: HBase, Cassandra
Use: Time-series, analytics, massive scale
```

#### Search Engines
```
Index: users
Documents:
  id: 1, name: "John Doe", bio: "Software engineer"
  id: 2, name: "Jane Doe", bio: "Product manager"

Query: search("engineer")
Result: [User 1]

Examples: Elasticsearch, Solr
Use: Full-text search, logging, analytics
```

## Scaling Databases

### Read Replicas

One primary (write) → Multiple secondaries (read-only):

```
Write Request
    │
    ▼
┌─────────────┐
│   Primary   │
│  (Read/Write)
└──────┬──────┘
       │ Replication
       ├────────────────┬────────────────┐
       ▼                ▼                ▼
   ┌────────┐      ┌────────┐      ┌────────┐
   │Replica1│      │Replica2│      │Replica3│
   │(Read)  │      │(Read)  │      │(Read)  │
   └────────┘      └────────┘      └────────┘

Advantages:
- Distribute read load
- Better fault tolerance
- Can do reporting on replica

Issues:
- Replica lag (eventual consistency)
- Write still bottlenecked at primary
```

### Sharding (Horizontal Partitioning)

Split data across multiple databases:

```
┌────────────────────────────┐
│    Shard Key: user_id      │
└────────────────────────────┘
         │
    ┌────┼────┬────┐
    ▼    ▼    ▼    ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Shard1│Shard2│Shard3│Shard4│
│user:1│user:2│user:3│user:4│
│user:5│user:6│user:7│user:8│
└──────┘└──────┘└──────┘└──────┘

Sharding strategy:
user_id % num_shards = shard_number

User 1: 1 % 4 = 1 → Shard 1
User 5: 5 % 4 = 1 → Shard 1
User 2: 2 % 4 = 2 → Shard 2

Advantages:
- Unlimited scalability
- Distribute write load
- Faster queries on subset

Issues:
- Complex queries across shards
- Resharding on growth
- Hot shards (uneven distribution)
```

### Denormalization

Duplicating data to avoid joins:

```
Normalized (Multiple queries):
users
  id | name
  1  | John

user_emails
  user_id | email
  1       | john@example.com

Query:
SELECT u.name, ue.email
FROM users u
JOIN user_emails ue ON u.id = ue.user_id
WHERE u.id = 1;

Denormalized (Single query):
users
  id | name | email
  1  | John | john@example.com

Query:
SELECT name, email FROM users WHERE id = 1;

Trade-off:
- Pro: Faster reads, fewer joins
- Con: Must update multiple places on write
```

---

# Caching Strategies

## Cache Levels

### L1: Application/Object Cache
In-process cache, fastest:

```java
@Cacheable("users")
public User getUser(Long id) {
    return userRepository.findById(id);
}
```

### L2: Distributed Cache
Separate cache layer, shared across servers:

```
Request 1 → Server 1 → Redis ✓ (hit)
Request 2 → Server 2 → Redis ✓ (hit, same cache)

Cache stored: { "user:1": {...} }
```

### L3: Database Cache
Built-in database caching (usually transparent)

### L4: CDN Cache
Geographic edge caching for static content:

```
Diagram:
User in NYC → CDN Edge (NYC) ✓ (fast)
User in Tokyo → CDN Edge (Tokyo) ✓ (fast)
```

## Cache Invalidation Strategies

### TTL (Time To Live)

```
Set: user = {...} with TTL = 3600 seconds
After 1 hour: Automatically deleted
Pro: Simple
Con: May serve stale data up to 1 hour
```

### Event-Based Invalidation

```
User updates profile:
  1. Update database
  2. Delete from cache: cache.delete("user:123")
  3. Next read fetches fresh data

Pro: Immediate consistency
Con: Must code invalidation everywhere
```

### Write-Through Cache

```
Write Request:
  1. Write to cache
  2. Write to database
  
If both succeed: Return success
If either fails: Return error

Pro: Cache always has latest
Con: Slower write (two writes)
```

### Write-Behind Cache

```
Write Request:
  1. Write to cache
  2. Return success immediately
  3. Asynchronously write to database

Pro: Fast writes
Con: Data loss if cache crashes before flush
```

## Cache Eviction Policies

When cache is full, which entry to remove?

### LRU (Least Recently Used)
Remove entry not accessed for longest time

```
Cache size: 3
Access order: A, B, C, A, B, D

After D added:
Cache full, C not used recently
Remove C: [A, B, D]
```

### LFU (Least Frequently Used)
Remove entry accessed least often

```
Cache size: 3
Access counts: A(5), B(3), C(1), D(10)

Cache full, need space
Remove C (accessed only 1 time)
```

### FIFO (First In First Out)
Remove oldest entry

```
Cache size: 3
Insert order: A, B, C, D

Cache full, remove first (A)
Result: [B, C, D]
```

---

# Message Queues & Async Processing

## Why Message Queues?

Decouple services, handle spikes, retry on failure:

```
Without Queue:
Request → Order Service → Payment Service → Email Service
If any fails: whole request fails

With Queue:
Request → Order Service → Queue
                            ├─► Payment Service (processes async)
                            └─► Email Service (processes async)
If Email fails: retry queue, doesn't affect other services
```

## Message Queue Patterns

### Request-Response (RPC)
Synchronous, wait for response:

```
Service A sends: "getUser:123" to Queue
Service B reads: "getUser:123"
Service B sends response: "{ id:123, name: John }"
Service A receives: waits for response
(Slow, defeats purpose of async)
```

### Pub-Sub (Publish-Subscribe)
Multiple consumers subscribe to topics:

```
Order Service publishes: "OrderCreated"
    │
    ├─► Payment Service (subscriber) listens
    ├─► Inventory Service (subscriber) listens
    └─► Notification Service (subscriber) listens

All process independently
```

### Work Queue
Tasks in queue, workers process:

```
Queue: [Task1, Task2, Task3]
       │         │         │
       ▼         ▼         ▼
   Worker1   Worker2   Worker3
   
Each worker picks task, processes, removes from queue
```

## Message Ordering

### Per-Key Ordering
Guarantee order within partition:

```
Topic: orders
Partition 0: [order:user1:1, order:user1:2, order:user1:3]
Partition 1: [order:user2:1, order:user2:2]

Orders for same user processed in order
Orders for different users may be parallel
```

### Global Ordering
All messages in order (single partition):

```
Queue: [msg1, msg2, msg3]
Process sequentially: msg1 → msg2 → msg3

Pro: Simple
Con: Can't parallelize, slower
```

## Dead Letter Queues

Handle poisoned messages (repeatedly fail):

```
Message processing fails
  │
  └─► Retry (up to 3 times)
       ├─ Attempt 1: FAIL
       ├─ Attempt 2: FAIL
       ├─ Attempt 3: FAIL
       │
       └─► Move to Dead Letter Queue
       
Later: Analyze failure, fix, replay
```

---

# Microservices Architecture

## Service Boundaries

Organize around business domains (Domain-Driven Design):

```
User Service Domain:
├─ User Management
├─ Authentication
└─ Profile

Order Service Domain:
├─ Order Creation
├─ Order Status
└─ Order History

Payment Service Domain:
├─ Payment Processing
├─ Refunds
└─ Payment History

Each service has:
- Own database
- Own API
- Own team
```

## Communication Patterns

### Synchronous (REST/gRPC)
Service A calls Service B directly, waits for response:

```
Service A (Order)
    │
    └─► HTTP GET http://payment-service/validate
        │
        └─► Service B (Payment)
            │
            └─► Response: { valid: true }
```

**Pros:** Simple, immediate feedback
**Cons:** Tight coupling, cascading failures

### Asynchronous (Message Queue)
Service A publishes event, Service B listens:

```
Service A (Order)
    │
    └─► Publish: "OrderCreated" to Queue
        │
        └─► Queue
            │
            └─► Service B (Payment) listens
                │
                └─► Processes when ready
```

**Pros:** Loose coupling, resilient
**Cons:** Complexity, eventual consistency

## Service Discovery

Finding service endpoints dynamically:

```
Without Discovery (hardcoded):
Service A: payment-service.example.com:8080
If service moves: breaks

With Discovery:
┌──────────────────────┐
│  Service Registry    │
├──────────────────────┤
│ payment-service → http://10.0.0.2:8080 │
│ order-service → http://10.0.0.3:8080   │
└──────────────────────┘
         ↑
Service A queries registry to find payment-service
If payment-service moves: registry updated, Service A finds new location
```

---

# API Design & Rate Limiting

## API Versioning Strategies

### URL Path Versioning
```
GET /api/v1/users
GET /api/v2/users

Pro: Clear, easy routing
Con: Multiple code paths to maintain
```

### Header Versioning
```
GET /api/users
Header: API-Version: 1

Pro: Clean URLs
Con: Less visible to developers
```

### Query Parameter
```
GET /api/users?version=1

Pro: Optional versioning
Con: Easy to miss
```

### Accept Header
```
GET /api/users
Header: Accept: application/vnd.api+json;version=1

Pro: RESTful
Con: Complex
```

## Rate Limiting Algorithms

### Token Bucket
Fill bucket with tokens at fixed rate, request costs 1 token:

```
Bucket capacity: 100 tokens
Refill rate: 10 tokens/second

Time 0: 100 tokens
Request: costs 1 → 99 tokens
Request: costs 1 → 98 tokens

Burst allowed: Can spend up to 100 tokens at once
Then refilled at 10/second
```

### Sliding Window
Count requests in last time window:

```
Window: 60 seconds
Limit: 100 requests/window

Time 0-10s: 50 requests ✓
Time 10-20s: 30 requests ✓ (total 80)
Time 20-30s: 30 requests ✗ (would be 110, over limit)

As time passes, old requests leave window
```

### Leaky Bucket
Requests leak out at fixed rate:

```
Bucket capacity: 100
Leak rate: 10 requests/second

Requests arrive at variable rate
Exit at constant 10/second
Overflow rejected

Smooths traffic flow
```

---

# Monitoring & Observability

## Three Pillars of Observability

### Metrics
Quantitative measurements:

```
Response time: 150ms
CPU usage: 45%
Memory: 2.3GB
Requests/sec: 1200
Error rate: 0.1%
Cache hit ratio: 92%
```

### Logs
Detailed events:

```
2024-11-05 10:23:45 INFO User login successful user_id=123
2024-11-05 10:23:46 ERROR Database connection timeout pool_size=100
2024-11-05 10:23:47 WARN Cache eviction triggered items_removed=50
```

### Traces
Request flow across services:

```
User Request
  ├─ Service A: 50ms
  │  ├─ Database query: 30ms
  │  └─ Cache lookup: 2ms
  ├─ Service B: 80ms
  │  ├─ Call to Service C: 60ms
  │  └─ Process: 20ms
  └─ Service C: 60ms
     ├─ API call: 50ms
     └─ Response: 10ms
     
Total: 190ms
Identify bottleneck: Service C API call taking 50ms
```

## SLOs, SLIs, SLAs

### SLO (Service Level Objective)
Internal target: 99.9% uptime

### SLI (Service Level Indicator)
Measured metric: Actual uptime is 99.95%

### SLA (Service Level Agreement)
External commitment: Customers pay if < 99.9% uptime

```
Example:
We commit (SLA): 99.9% uptime
Target internally (SLO): 99.95% uptime
Actual measured (SLI): 99.97% uptime
Result: Exceeding commitment ✓
```

---

# Disaster Recovery & High Availability

## RTO and RPO

### RPO (Recovery Point Objective)
Maximum acceptable data loss

```
RPO = 1 hour
Last backup: 10:00
Disaster at: 14:00
Data from 10:00-14:00 is lost (4 hours of work)
```

### RTO (Recovery Time Objective)
Maximum acceptable downtime

```
RTO = 30 minutes
Disaster at: 14:00
System back up: 14:30
30 minutes of downtime
```

## Replication Strategies

### Synchronous Replication
Primary waits for replica confirmation:

```
Write to Primary
  ├─► Replica 1: ACK ✓
  └─► Replica 2: ACK ✓
  
Return to client: Success

Pro: No data loss
Con: Slower writes (wait for all replicas)
```

### Asynchronous Replication
Primary doesn't wait:

```
Write to Primary
  └─► Return to client: Success immediately
      ├─► Replica 1: replicating...
      └─► Replica 2: replicating...

Pro: Fast writes
Con: May lose data if primary crashes before replicating
```

## Failover Mechanisms

### Automatic Failover
Detect failure, promote replica automatically:

```
Primary (10.0.0.1) CRASHES
  │
  └─► Health Check detects failure
      └─► Promote Replica (10.0.0.2) to Primary
          └─► Update DNS: api.example.com → 10.0.0.2
              └─► Clients reconnect to new primary

Time: ~30 seconds (depends on health check frequency)
```

### Manual Failover
Operator promotes replica:

```
Primary CRASHES
  │
  └─► Monitor alerts on-call engineer
      └─► Engineer logs in, runs: promote_replica.sh
          └─► Replica promoted
              └─► Clients reconnect

Time: Minutes to hours (depends on engineer response)
```

---

## Architecture Decision Matrix

When choosing architecture pattern:

| Requirement | Monolith | Microservices | Serverless |
|-----------|----------|---------------|-----------|
| **Scalability** | Limited | Excellent | Excellent |
| **Complexity** | Low | High | Medium |
| **Cost at Scale** | High | Medium | Variable |
| **Deployment** | Simple | Complex | Simple |
| **Team Size** | 1-10 | 10+ | 1-5 |
| **Start-up** | ✓ Fast | ✗ Slow | ✓ Very Fast |
| **Maintenance** | Simple | Complex | Simple |
| **Latency** | Low | Medium-High | Variable |

---

## Design Patterns Summary

| Pattern | Use Case | Trade-offs |
|---------|----------|-----------|
| **Load Balancer** | Distribute traffic | Added latency |
| **Caching** | Reduce DB load | Stale data possible |
| **Read Replicas** | Scale reads | Replication lag |
| **Sharding** | Scale writes/data | Complex queries |
| **Message Queue** | Async processing | Eventual consistency |
| **CDN** | Serve static fast | Invalidation complexity |
| **Circuit Breaker** | Prevent cascades | Complexity |
| **Bulkhead** | Isolate failures | Resource overhead |

This guide covers industry-standard system design concepts! 🚀
