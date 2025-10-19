# Frequently Asked Questions

Common questions and answers about @hy_ong/monitor.

## Table of Contents

- [General Questions](#general-questions)
- [Usage Questions](#usage-questions)
- [Common Pitfalls](#common-pitfalls)
- [Performance](#performance)
- [Comparison with Other Solutions](#comparison-with-other-solutions)
- [Troubleshooting](#troubleshooting)

---

## General Questions

### What is a Monitor?

A **monitor** is a synchronization construct that ensures mutual exclusion - only one async context can execute critical sections at a time. It's commonly used in concurrent programming to protect shared state.

Think of it like a bathroom key: only one person can use the bathroom at a time. When you're done, you return the key so someone else can use it.

### Why do I need this?

JavaScript is single-threaded, but **async operations can interleave**. This can cause race conditions:

```typescript
// WITHOUT Monitor - Race condition!
let balance = 100;

async function withdraw(amount: number) {
  const current = balance; // Read
  await delay(100);        // Async gap!
  balance = current - amount; // Write
}

// Both read balance=100, both subtract, final balance is wrong!
await Promise.all([withdraw(50), withdraw(50)]);
console.log(balance); // Could be 50 instead of 0!
```

```typescript
// WITH Monitor - Safe!
const monitor = new Monitor();

async function withdraw(amount: number) {
  await monitor.synchronize(async () => {
    const current = balance;
    await delay(100);
    balance = current - amount;
  });
}

await Promise.all([withdraw(50), withdraw(50)]);
console.log(balance); // Always 0
```

### Is this the same as Ruby's Monitor?

Yes! This is a complete implementation of Ruby's Monitor class, adapted for TypeScript's async/await model. All Ruby Monitor APIs are available, including method aliases like `mon_enter` (as `monEnter`).

### Do I need this if I'm using Node.js?

**Yes, if you have shared mutable state** across async operations. Even though Node.js is single-threaded, async operations can interleave and cause race conditions.

### What's the difference between Monitor and Mutex?

They're very similar! A **Mutex** (mutual exclusion) is just a lock. A **Monitor** is a mutex + condition variables, providing more powerful synchronization patterns like wait/signal.

---

## Usage Questions

### When should I use `synchronize()` vs `enter()`/`exit()`?

**Prefer `synchronize()`** - it's safer and cleaner:

```typescript
// GOOD: Automatic cleanup
await monitor.synchronize(async () => {
  // Critical section
});

// OKAY: Manual control (use if you need it)
const owner = await monitor.enter();
try {
  // Critical section
} finally {
  monitor.exit(owner);
}
```

Use manual `enter()`/`exit()` only when:
- You need to pass the lock across function boundaries
- You're implementing complex locking patterns
- You need `tryEnter()` for non-blocking acquire

### Can I nest `synchronize()` calls?

**No!** This will deadlock:

```typescript
// DON'T DO THIS - Deadlock!
await monitor.synchronize(async () => {
  await monitor.synchronize(async () => {
    // This will never run!
  });
});
```

The monitor doesn't support re-entrancy. If you need nested locking, restructure your code.

### How do I use condition variables?

Condition variables are for wait/signal patterns:

```typescript
const monitor = new Monitor();
const cond = monitor.newCond();
let ready = false;

// Waiter
await monitor.synchronize(async () => {
  while (!ready) {
    await cond.wait(); // Release lock and wait
  }
  // Lock reacquired, ready is true
});

// Signaler
await monitor.synchronize(async () => {
  ready = true;
  cond.signal(); // Wake up one waiter
});
```

**Important:** Always use `wait()` inside `synchronize()` and always check the condition in a `while` loop!

### Why do I need to pass `owner` to `exit()`?

JavaScript doesn't have thread-local storage like Ruby does. We can't automatically track "which async context owns the lock," so you must pass the `owner` object to prove you own it.

This prevents bugs where code accidentally releases someone else's lock.

### Can I use one ConditionVariable with multiple Monitors?

**No!** Each ConditionVariable is tied to one Monitor. Create it with `monitor.newCond()`:

```typescript
const monitor = new Monitor();
const cond = monitor.newCond(); // Tied to this monitor

// Don't try to use this cond with a different monitor!
```

---

## Common Pitfalls

### Pitfall 1: Forgetting to await

```typescript
// WRONG - Not awaiting!
monitor.synchronize(async () => {
  counter++;
});

// RIGHT
await monitor.synchronize(async () => {
  counter++;
});
```

If you don't `await`, the synchronization doesn't work!

### Pitfall 2: Not using finally with manual locks

```typescript
// WRONG - If error throws, lock is never released!
const owner = await monitor.enter();
doSomething();
monitor.exit(owner);

// RIGHT - Always use try/finally
const owner = await monitor.enter();
try {
  doSomething();
} finally {
  monitor.exit(owner);
}
```

### Pitfall 3: Doing I/O while holding lock

```typescript
// BAD - Holding lock during slow I/O
await monitor.synchronize(async () => {
  const data = await fetchFromDatabase(); // Slow!
  sharedState.update(data);
});

// BETTER - Only lock for the update
const data = await fetchFromDatabase();
await monitor.synchronize(async () => {
  sharedState.update(data);
});
```

Only hold locks for the minimum time necessary.

### Pitfall 4: Using if instead of while with wait()

```typescript
// WRONG - Using if
await monitor.synchronize(async () => {
  if (!ready) {
    await cond.wait();
  }
  // ready might still be false due to spurious wakeup!
});

// RIGHT - Using while
await monitor.synchronize(async () => {
  while (!ready) {
    await cond.wait();
  }
  // ready is definitely true here
});
```

Always use `while` loops with `wait()` to handle spurious wakeups.

### Pitfall 5: Deadlock with multiple monitors

```typescript
const monitorA = new Monitor();
const monitorB = new Monitor();

// WRONG - Can deadlock!
// Task 1:
await monitorA.synchronize(async () => {
  await monitorB.synchronize(async () => { });
});

// Task 2:
await monitorB.synchronize(async () => {
  await monitorA.synchronize(async () => { });
});
```

If you need multiple locks, always acquire them in the same order.

---

## Performance

### Is Monitor slower than manual locks?

Monitor has minimal overhead - just a queue and a boolean flag. The performance cost is negligible for most use cases.

**Benchmarks** (on M1 Mac):
- `synchronize()`: ~1-2 microseconds per call
- `enter()`/`exit()`: ~0.5-1 microseconds per call

### Should I use one Monitor or many?

**Use separate monitors for independent state:**

```typescript
// GOOD - Separate monitors for independent state
const accountMonitor = new Monitor();
const cacheMonitor = new Monitor();

// BAD - One monitor for everything (unnecessary contention)
const globalMonitor = new Monitor();
```

This reduces lock contention and improves parallelism.

### Does Monitor block the event loop?

**No!** Monitor uses async/await, not blocking. Waiting for a lock yields to the event loop, so other code can run.

---

## Comparison with Other Solutions

### Monitor vs Promise Queues

**Promise Queue:**
```typescript
let queue = Promise.resolve();

queue = queue.then(async () => {
  // Critical section
});
```

**Monitor:**
```typescript
await monitor.synchronize(async () => {
  // Critical section
});
```

**Why Monitor is better:**
- ✅ Cleaner API
- ✅ Condition variables for complex patterns
- ✅ Try-lock support
- ✅ Lock state inspection

### Monitor vs async-mutex package

Both are good! Key differences:

| Feature | @hy_ong/monitor | async-mutex |
|---------|-----------------|-------------|
| Condition Variables | ✅ Yes | ❌ No |
| Ruby compatible API | ✅ Yes | ❌ No |
| MonitorMixin | ✅ Yes | ❌ No |
| Simpler API | ✅ Yes | ⚠️ More options |

Choose Monitor if you need condition variables or Ruby compatibility.

### Monitor vs Semaphore

**Monitor** = 1 lock at a time (mutex)
**Semaphore** = N concurrent accesses

For mutual exclusion, use Monitor. For limiting concurrency (e.g., max 5 concurrent API calls), use a semaphore.

---

## Troubleshooting

### "ThreadError: current thread not owner"

You're trying to `exit()` with the wrong owner:

```typescript
const owner1 = await monitor.enter();
const owner2 = await monitor.enter(); // This will wait

monitor.exit(owner2); // ERROR! owner2 doesn't own the lock
```

**Fix:** Always exit with the same owner from enter.

### Deadlock - code hangs forever

Common causes:

1. **Nested synchronize:**
   ```typescript
   await monitor.synchronize(async () => {
     await monitor.synchronize(async () => { }); // DEADLOCK
   });
   ```

2. **Multiple monitors in different order:**
   ```typescript
   // Task 1: A then B
   // Task 2: B then A
   // = DEADLOCK
   ```

3. **Forgot to signal:**
   ```typescript
   await cond.wait(); // Nobody ever calls cond.signal()!
   ```

**Debug tip:** Add logging to see where locks are acquired/released.

### Memory leak with ConditionVariable

If you create condition variables in a loop without cleaning up, you might leak memory:

```typescript
// BAD
while (true) {
  const cond = monitor.newCond(); // Leaking!
}

// GOOD - Reuse condition variables
const cond = monitor.newCond();
while (true) {
  // Use the same cond
}
```

### TypeScript type errors

Make sure you have:
```json
{
  "compilerOptions": {
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

---

## Still Have Questions?

- Check the [API Reference](API-Reference) for detailed method documentation
- See [Examples](Examples) for more usage patterns
- Open an issue on [GitHub](https://github.com/hy-ong/monitor/issues)
