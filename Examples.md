# Examples

Practical examples and common patterns for using @hy_ong/monitor.

## Table of Contents

- [Basic Synchronization](#basic-synchronization)
- [Manual Lock Control](#manual-lock-control)
- [Condition Variables](#condition-variables)
- [Common Patterns](#common-patterns)
- [Advanced Patterns](#advanced-patterns)
- [Real-World Use Cases](#real-world-use-cases)

---

## Basic Synchronization

### Protecting Shared State

```typescript
import { Monitor } from '@hy_ong/monitor';

const monitor = new Monitor();
let balance = 1000;

async function withdraw(amount: number) {
  await monitor.synchronize(async () => {
    if (balance >= amount) {
      // Simulate async operation
      await new Promise(resolve => setTimeout(resolve, 100));
      balance -= amount;
      return true;
    }
    return false;
  });
}

// Multiple concurrent withdrawals - balance is always correct
await Promise.all([
  withdraw(100),
  withdraw(200),
  withdraw(300)
]);
```

### Simple Counter

```typescript
const monitor = new Monitor();
let counter = 0;

async function increment() {
  await monitor.synchronize(async () => {
    counter++;
  });
}

// Run 100 concurrent increments
await Promise.all(
  Array.from({ length: 100 }, () => increment())
);

console.log(counter); // Always 100, never less
```

---

## Manual Lock Control

### Try-Lock Pattern

```typescript
const monitor = new Monitor();

async function tryDoWork() {
  const owner = monitor.tryEnter();

  if (owner) {
    try {
      console.log('Got lock, doing work');
      await doExpensiveWork();
    } finally {
      monitor.exit(owner);
    }
  } else {
    console.log('Lock busy, skipping');
  }
}
```

### Lock with Timeout Simulation

```typescript
async function enterWithTimeout(monitor: Monitor, timeoutMs: number) {
  const start = Date.now();

  while (Date.now() - start < timeoutMs) {
    const owner = monitor.tryEnter();
    if (owner) {
      return owner;
    }
    await new Promise(resolve => setTimeout(resolve, 10));
  }

  throw new Error('Lock timeout');
}

// Usage
try {
  const owner = await enterWithTimeout(monitor, 5000);
  try {
    // Work here
  } finally {
    monitor.exit(owner);
  }
} catch (error) {
  console.log('Could not acquire lock within 5 seconds');
}
```

---

## Condition Variables

### Basic Wait/Signal

```typescript
const monitor = new Monitor();
const cond = monitor.newCond();
let messageReady = false;
let message = '';

// Receiver
async function waitForMessage() {
  await monitor.synchronize(async () => {
    while (!messageReady) {
      await cond.wait();
    }
    console.log('Received:', message);
    messageReady = false;
  });
}

// Sender
async function sendMessage(msg: string) {
  await monitor.synchronize(async () => {
    message = msg;
    messageReady = true;
    cond.signal();
  });
}

// Usage
const receiver = waitForMessage();
await sendMessage('Hello, World!');
await receiver;
```

### Wait with Timeout

```typescript
const monitor = new Monitor();
const cond = monitor.newCond();

async function waitForEvent() {
  await monitor.synchronize(async () => {
    const signaled = await cond.wait(5000); // 5 second timeout

    if (signaled) {
      console.log('Event occurred!');
    } else {
      console.log('Timeout - event did not occur');
    }
  });
}
```

### Broadcast to Multiple Waiters

```typescript
const monitor = new Monitor();
const cond = monitor.newCond();
let ready = false;

// Multiple waiters
async function waiter(id: number) {
  await monitor.synchronize(async () => {
    while (!ready) {
      await cond.wait();
    }
    console.log(`Waiter ${id} proceeding`);
  });
}

// Start multiple waiters
const waiters = Promise.all([
  waiter(1),
  waiter(2),
  waiter(3)
]);

// Signal all at once
await monitor.synchronize(async () => {
  ready = true;
  cond.broadcast(); // Wake all waiters
});

await waiters;
```

---

## Common Patterns

### Producer-Consumer Queue

```typescript
const monitor = new Monitor();
const notEmpty = monitor.newCond();
const notFull = monitor.newCond();
const queue: number[] = [];
const MAX_SIZE = 10;

// Producer
async function produce(item: number) {
  await monitor.synchronize(async () => {
    // Wait while queue is full
    while (queue.length >= MAX_SIZE) {
      await notFull.wait();
    }

    queue.push(item);
    console.log(`Produced: ${item}, Queue size: ${queue.length}`);

    // Signal that queue is not empty
    notEmpty.signal();
  });
}

// Consumer
async function consume(): Promise<number> {
  return await monitor.synchronize(async () => {
    // Wait while queue is empty
    while (queue.length === 0) {
      await notEmpty.wait();
    }

    const item = queue.shift()!;
    console.log(`Consumed: ${item}, Queue size: ${queue.length}`);

    // Signal that queue is not full
    notFull.signal();

    return item;
  });
}

// Usage
const producers = Promise.all([
  produce(1),
  produce(2),
  produce(3)
]);

const consumers = Promise.all([
  consume(),
  consume(),
  consume()
]);

await Promise.all([producers, consumers]);
```

### Resource Pool

```typescript
class ResourcePool {
  private monitor = new Monitor();
  private available = this.monitor.newCond();
  private resources: Resource[] = [];

  constructor(size: number) {
    for (let i = 0; i < size; i++) {
      this.resources.push(new Resource(i));
    }
  }

  async acquire(): Promise<Resource> {
    return await this.monitor.synchronize(async () => {
      // Wait until a resource is available
      await this.available.waitUntil(() => this.resources.length > 0);
      return this.resources.pop()!;
    });
  }

  async release(resource: Resource): Promise<void> {
    await this.monitor.synchronize(async () => {
      this.resources.push(resource);
      this.available.signal();
    });
  }
}

// Usage
const pool = new ResourcePool(5);

async function useResource() {
  const resource = await pool.acquire();
  try {
    await resource.doWork();
  } finally {
    await pool.release(resource);
  }
}
```

### Read-Write Lock (Simple)

```typescript
class ReadWriteLock {
  private monitor = new Monitor();
  private canRead = this.monitor.newCond();
  private canWrite = this.monitor.newCond();
  private readers = 0;
  private writer = false;

  async readLock(): Promise<() => void> {
    await this.monitor.synchronize(async () => {
      // Wait while there's a writer
      await this.canRead.waitWhile(() => this.writer);
      this.readers++;
    });

    return () => this.readUnlock();
  }

  private async readUnlock() {
    await this.monitor.synchronize(async () => {
      this.readers--;
      if (this.readers === 0) {
        this.canWrite.signal();
      }
    });
  }

  async writeLock(): Promise<() => void> {
    await this.monitor.synchronize(async () => {
      // Wait while there are readers or another writer
      await this.canWrite.waitWhile(() => this.readers > 0 || this.writer);
      this.writer = true;
    });

    return () => this.writeUnlock();
  }

  private async writeUnlock() {
    await this.monitor.synchronize(async () => {
      this.writer = false;
      this.canRead.broadcast();
      this.canWrite.signal();
    });
  }
}
```

---

## Advanced Patterns

### Extending Classes with MonitorMixin

```typescript
import { MonitorMixin } from '@hy_ong/monitor';

class BankAccount extends MonitorMixin {
  private balance = 0;

  async deposit(amount: number): Promise<number> {
    return await this.synchronize(async () => {
      this.balance += amount;
      return this.balance;
    });
  }

  async withdraw(amount: number): Promise<boolean> {
    return await this.synchronize(async () => {
      if (this.balance >= amount) {
        this.balance -= amount;
        return true;
      }
      return false;
    });
  }

  async getBalance(): Promise<number> {
    return await this.synchronize(() => this.balance);
  }
}

const account = new BankAccount();
await account.deposit(1000);
await account.withdraw(500);
console.log(await account.getBalance()); // 500
```

### Augmenting Existing Objects

```typescript
import { MonitorMixin } from '@hy_ong/monitor';

const cache = {
  data: new Map<string, any>(),
  hits: 0,
  misses: 0
};

const threadSafeCache = MonitorMixin.extendObject(cache);

async function get(key: string) {
  return await threadSafeCache.synchronize(async () => {
    if (threadSafeCache.data.has(key)) {
      threadSafeCache.hits++;
      return threadSafeCache.data.get(key);
    } else {
      threadSafeCache.misses++;
      return null;
    }
  });
}

async function set(key: string, value: any) {
  await threadSafeCache.synchronize(async () => {
    threadSafeCache.data.set(key, value);
  });
}
```

### Barrier Synchronization

```typescript
class Barrier {
  private monitor = new Monitor();
  private cond = this.monitor.newCond();
  private count = 0;

  constructor(private parties: number) {}

  async await(): Promise<void> {
    await this.monitor.synchronize(async () => {
      this.count++;

      if (this.count === this.parties) {
        // Last one to arrive - wake everyone
        this.count = 0;
        this.cond.broadcast();
      } else {
        // Wait for others
        const initialCount = this.count;
        await this.cond.waitUntil(() => this.count !== initialCount);
      }
    });
  }
}

// Usage: synchronize 3 tasks
const barrier = new Barrier(3);

async function task(id: number) {
  console.log(`Task ${id} working...`);
  await doWork();

  console.log(`Task ${id} waiting at barrier`);
  await barrier.await();

  console.log(`Task ${id} proceeding after barrier`);
}

await Promise.all([task(1), task(2), task(3)]);
```

---

## Real-World Use Cases

### API Rate Limiter

```typescript
class RateLimiter {
  private monitor = new Monitor();
  private canProceed = this.monitor.newCond();
  private tokens: number;

  constructor(
    private maxTokens: number,
    private refillRate: number // tokens per second
  ) {
    this.tokens = maxTokens;
    this.startRefill();
  }

  async acquire(tokens = 1): Promise<void> {
    await this.monitor.synchronize(async () => {
      await this.canProceed.waitUntil(() => this.tokens >= tokens);
      this.tokens -= tokens;
    });
  }

  private startRefill() {
    setInterval(() => {
      this.monitor.synchronize(async () => {
        this.tokens = Math.min(this.tokens + this.refillRate, this.maxTokens);
        this.canProceed.broadcast();
      });
    }, 1000);
  }
}

// Usage
const limiter = new RateLimiter(10, 2); // 10 tokens max, refill 2/sec

async function callAPI() {
  await limiter.acquire();
  return await fetch('https://api.example.com/data');
}
```

### Cache with Size Limit

```typescript
class LRUCache<K, V> extends MonitorMixin {
  private cache = new Map<K, V>();

  constructor(private maxSize: number) {
    super();
  }

  async get(key: K): Promise<V | undefined> {
    return await this.synchronize(async () => {
      const value = this.cache.get(key);
      if (value !== undefined) {
        // Move to end (most recently used)
        this.cache.delete(key);
        this.cache.set(key, value);
      }
      return value;
    });
  }

  async set(key: K, value: V): Promise<void> {
    await this.synchronize(async () => {
      // Remove if exists
      this.cache.delete(key);

      // Add to end
      this.cache.set(key, value);

      // Evict oldest if over size
      if (this.cache.size > this.maxSize) {
        const oldest = this.cache.keys().next().value;
        this.cache.delete(oldest);
      }
    });
  }
}
```

### Job Queue with Workers

```typescript
class JobQueue<T> {
  private monitor = new Monitor();
  private hasJobs = this.monitor.newCond();
  private jobs: T[] = [];
  private stopped = false;

  async enqueue(job: T): Promise<void> {
    await this.monitor.synchronize(async () => {
      this.jobs.push(job);
      this.hasJobs.signal();
    });
  }

  async dequeue(): Promise<T | null> {
    return await this.monitor.synchronize(async () => {
      await this.hasJobs.waitUntil(() => this.jobs.length > 0 || this.stopped);

      if (this.stopped && this.jobs.length === 0) {
        return null;
      }

      return this.jobs.shift()!;
    });
  }

  async stop(): Promise<void> {
    await this.monitor.synchronize(async () => {
      this.stopped = true;
      this.hasJobs.broadcast();
    });
  }
}

// Worker
async function worker(queue: JobQueue<Job>) {
  while (true) {
    const job = await queue.dequeue();
    if (job === null) break;

    await processJob(job);
  }
}
```

---

## Performance Tips

1. **Keep critical sections small** - Only synchronize the minimum necessary code
2. **Avoid blocking operations** - Don't do I/O inside `synchronize()` unless necessary
3. **Use tryEnter for optional work** - Skip work if lock is busy
4. **Prefer synchronize over manual enter/exit** - Less error-prone
5. **Use condition variables wisely** - Don't busy-wait, use proper wait/signal

---

## Next Steps

- Read the [API Reference](API-Reference) for complete method documentation
- Check the [FAQ](FAQ) for common questions and pitfalls
- See the [Changelog](Changelog) for version history
