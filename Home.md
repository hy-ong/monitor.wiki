# Welcome to @hy_ong/monitor Wiki

A complete TypeScript implementation of Ruby's Monitor class for synchronization in async/await code.

## Quick Links

- **[Installation](Installation)** - How to install the package
- **[API Reference](API-Reference)** - Complete API documentation
- **[Examples](Examples)** - Code examples and patterns
- **[FAQ](FAQ)** - Frequently asked questions
- **[Changelog](Changelog)** - Version history and updates

## What is Monitor?

In concurrent programming, a **monitor** is a synchronization construct that allows threads (or async contexts) to have mutual exclusion and wait for certain conditions to become true. This package brings Ruby's elegant Monitor API to TypeScript's async/await world.

## Features

- 🔒 **Mutual Exclusion** - Ensures only one async context executes critical sections at a time
- 🔄 **Condition Variables** - Wait/signal patterns for complex synchronization scenarios
- 🎯 **Ruby Compatible** - Complete implementation of Ruby's Monitor API
- 📦 **Zero Dependencies** - Pure TypeScript with no external dependencies
- ✅ **Fully Tested** - 37 comprehensive tests with 100% coverage
- 📝 **Well Documented** - Complete JSDoc comments for all public APIs

## Quick Example

```typescript
import { Monitor } from '@hy_ong/monitor';

const monitor = new Monitor();
let counter = 0;

// Multiple concurrent operations - never lose updates
await Promise.all([
  monitor.synchronize(async () => { counter++; }),
  monitor.synchronize(async () => { counter++; }),
  monitor.synchronize(async () => { counter++; })
]);

console.log(counter); // Always 3
```

## When to Use Monitor?

Use Monitor when you need to:

- **Protect shared state** in async operations
- **Coordinate** between multiple async contexts
- **Implement** producer-consumer patterns
- **Wait for conditions** to become true
- **Ensure** thread-safety in concurrent code

## Resources

- **GitHub**: [hy-ong/monitor](https://github.com/hy-ong/monitor)
- **npm**: [@hy_ong/monitor](https://www.npmjs.com/package/@hy_ong/monitor)
- **License**: MIT

## Getting Started

1. [Install the package](Installation)
2. Check out [basic examples](Examples#basic-synchronization)
3. Read the [API Reference](API-Reference)
4. Explore [advanced patterns](Examples#advanced-patterns)
