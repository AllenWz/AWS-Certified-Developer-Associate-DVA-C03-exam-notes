---
tags: [aws, dva-c02, domain-4, caching, performance, optimization, flashcard]
domain: Troubleshooting and Optimization (18%)
---

# Amazon ElastiCache

## 1. Core Exam Mechanics (The 20%)
- **In-Memory Caching Engines:**
  - **Redis:** Persistence (AOF/snapshots), Multi-AZ with automatic failover, Read Replicas, complex data structures (Sorted Sets for **leaderboards**, Hashes, Pub/Sub), encryption in transit/at rest + Redis AUTH.
  - **Memcached:** Multi-threaded architecture, pure in-memory key-value object caching, horizontal sharding across nodes, no persistence, no Multi-AZ failover.
- **Caching Strategies (Frequent Exam Scenarios!):**
  - **Lazy Loading (Cache-Aside):** Application checks cache first; on *cache miss*, reads from DB and writes to cache.
    - *Pros:* Only requested data is cached; node failures aren't fatal.
    - *Cons:* Cache miss penalty (3 network trips); risk of **stale data** until TTL expires.
  - **Write-Through:** Application writes to cache and DB simultaneously on every write.
    - *Pros:* Data in cache is never stale.
    - *Cons:* Write latency penalty; caches data that may never be read (combine with TTL to prevent wasted memory).

## 2. High-Yield Flashcards (SRS)
- Q: When should you choose Amazon ElastiCache for Redis over Memcached?
  - A: When you need Multi-AZ automatic failover, data persistence, read replicas, encryption, or advanced data structures like Sorted Sets (e.g., gaming leaderboards).
- Q: What is the primary trade-off of the Lazy Loading (Cache-Aside) strategy compared to Write-Through caching?
  - A: Lazy Loading avoids caching unused data and survives cache node failures gracefully, but suffers from initial cache-miss latency and potential stale data until TTL expiration.
