# API Reference

Complete API documentation for @hy_ong/monitor.

## Table of Contents

- [Monitor Class](#monitor-class)
- [MonitorMixin Class](#monitormixin-class)
- [ConditionVariable Class](#conditionvariable-class)
- [Error Classes](#error-classes)
- [Type Definitions](#type-definitions)

---

## Monitor Class

The main synchronization class for mutual exclusion in async/await code.

### Constructor

#### `new Monitor()`

Creates a new Monitor instance.

```typescript
const monitor = new Monitor();
```

---

### Methods

#### `synchronize<T>(block: () => T | Promise<T>): Promise<T>`

Executes a function with exclusive access to the monitor. Automatically handles lock acquisition and release.

**Parameters:**
- `block` - The function to execute with exclusive access

**Returns:** Promise that resolves to the return value of the block

**Example:**
```typescript
const result = await monitor.synchronize(async () => {
  // Critical section
  return 42;
});
```

**Overload:**
```typescript
synchronize<T>(block: (owner: LockOwner, monitor: Monitor) => T | Promise<T>): Promise<T>
```

When the block accepts parameters, it receives the lock owner and monitor instance.

---

#### `enter(): Promise<LockOwner>`

Acquires the monitor lock. Must be paired with `exit()`.

**Returns:** Promise that resolves to a LockOwner object

**Example:**
```typescript
const owner = await monitor.enter();
try {
  // Critical section
} finally {
  monitor.exit(owner);
}
```

---

#### `exit(owner: LockOwner): void`

Releases the monitor lock.

**Parameters:**
- `owner` - The LockOwner object returned from `enter()`

**Throws:**
- `ThreadError` - If the owner doesn't match the current lock holder

---

#### `tryEnter(): LockOwner | null`

Attempts to acquire the lock without blocking.

**Returns:** LockOwner if successful, null if lock is already held

**Example:**
```typescript
const owner = monitor.tryEnter();
if (owner) {
  try {
    // Critical section
  } finally {
    monitor.exit(owner);
  }
} else {
  console.log('Lock is busy');
}
```

---

#### `newCond(): ConditionVariable`

Creates a new condition variable associated with this monitor.

**Returns:** A new ConditionVariable instance

**Example:**
```typescript
const cond = monitor.newCond();
```

---

#### `monLocked(): boolean`

Checks if the monitor is currently locked.

**Returns:** true if locked, false otherwise

---

#### `monOwned(owner?: LockOwner): boolean`

Checks if the specified owner holds the lock.

**Parameters:**
- `owner` - Optional LockOwner to check. If omitted, checks current lock state

**Returns:** true if the owner holds the lock

---

### Ruby Method Aliases

For compatibility with Ruby's Monitor API:

#### `monEnter(): Promise<LockOwner>`
Alias for `enter()`

#### `monExit(owner: LockOwner): void`
Alias for `exit(owner)`

#### `monTryEnter(): LockOwner | null`
Alias for `tryEnter()`

#### `tryMonEnter(): LockOwner | null`
Alias for `tryEnter()`

#### `monSynchronize<T>(block: () => T | Promise<T>): Promise<T>`
Alias for `synchronize(block)`

---

## MonitorMixin Class

A mixin class that provides monitor functionality. Can be extended or used to augment objects.

### Constructor

#### `new MonitorMixin()`

Creates a new MonitorMixin instance. Usually extended rather than instantiated directly.

---

### Methods

All methods from the Monitor class are available, plus:

#### `static extendObject<T>(obj: T): T & MonitorMixin`

Extends an existing object with monitor functionality.

**Parameters:**
- `obj` - The object to extend

**Returns:** The same object with monitor methods added

**Example:**
```typescript
const myObject = { value: 0 };
const monitored = MonitorMixin.extendObject(myObject);

await monitored.synchronize(async () => {
  monitored.value++;
});
```

---

### Usage in Classes

```typescript
class Counter extends MonitorMixin {
  private value = 0;

  async increment(): Promise<number> {
    return await this.synchronize(async () => {
      this.value++;
      return this.value;
    });
  }
}
```

---

## ConditionVariable Class

Condition variable for wait/signal synchronization patterns.

**Note:** ConditionVariable instances should only be created via `monitor.newCond()`, not directly.

### Methods

#### `wait(timeout?: number): Promise<boolean>`

Releases the lock and waits for a signal. Reacquires the lock before returning.

**Parameters:**
- `timeout` - Optional timeout in milliseconds

**Returns:** Promise that resolves to:
- `true` if signaled
- `false` if timed out

**Example:**
```typescript
await monitor.synchronize(async () => {
  const signaled = await cond.wait(5000); // 5 second timeout
  if (signaled) {
    console.log('Condition was signaled');
  } else {
    console.log('Timeout');
  }
});
```

---

#### `waitWhile(condition: () => boolean, timeout?: number): Promise<boolean>`

Waits while the condition function returns true.

**Parameters:**
- `condition` - Function that returns true while waiting should continue
- `timeout` - Optional timeout in milliseconds

**Returns:** Promise that resolves to:
- `true` if condition became false
- `false` if timed out

**Example:**
```typescript
await monitor.synchronize(async () => {
  await cond.waitWhile(() => queue.length === 0);
  // Queue now has items
});
```

---

#### `waitUntil(condition: () => boolean, timeout?: number): Promise<boolean>`

Waits until the condition function returns true.

**Parameters:**
- `condition` - Function that returns true when waiting should stop
- `timeout` - Optional timeout in milliseconds

**Returns:** Promise that resolves to:
- `true` if condition became true
- `false` if timed out

**Example:**
```typescript
await monitor.synchronize(async () => {
  await cond.waitUntil(() => ready === true);
  // Resource is now ready
});
```

---

#### `signal(): void`

Wakes up the first waiting context.

**Example:**
```typescript
await monitor.synchronize(async () => {
  ready = true;
  cond.signal(); // Wake up one waiter
});
```

---

#### `broadcast(): void`

Wakes up all waiting contexts.

**Example:**
```typescript
await monitor.synchronize(async () => {
  allReady = true;
  cond.broadcast(); // Wake up all waiters
});
```

---

## Error Classes

### MonitorError

Base error class for monitor-related errors.

```typescript
class MonitorError extends Error {
  name: "MonitorError";
}
```

**Thrown when:**
- Monitor operations are used incorrectly

---

### ThreadError

Error thrown for thread-safety violations.

```typescript
class ThreadError extends Error {
  name: "ThreadError";
}
```

**Thrown when:**
- Trying to unlock from a different context than the lock holder
- Lock owner mismatch in `exit()`

---

## Type Definitions

### LockOwner

Represents ownership of a monitor lock.

```typescript
interface LockOwner {
  id: symbol;      // Unique identifier for this lock acquisition
  count: number;   // Re-entrance count
}
```

**Note:** This is an opaque type. You should not inspect or modify its properties.

---

## Usage Patterns

### Pattern 1: Automatic Lock Management

```typescript
await monitor.synchronize(async () => {
  // Lock acquired automatically
  // Your code here
  // Lock released automatically
});
```

### Pattern 2: Manual Lock Control

```typescript
const owner = await monitor.enter();
try {
  // Your code here
} finally {
  monitor.exit(owner);
}
```

### Pattern 3: Try Lock

```typescript
const owner = monitor.tryEnter();
if (owner) {
  try {
    // Got the lock
  } finally {
    monitor.exit(owner);
  }
} else {
  // Lock was busy, do something else
}
```

### Pattern 4: Condition Wait/Signal

```typescript
// Waiter
await monitor.synchronize(async () => {
  while (!condition) {
    await cond.wait();
  }
  // Condition is now true
});

// Signaler
await monitor.synchronize(async () => {
  condition = true;
  cond.signal();
});
```

---

## Next Steps

- See [Examples](Examples) for more usage patterns
- Check the [FAQ](FAQ) for common questions
- Read about [common pitfalls](FAQ#common-pitfalls)
