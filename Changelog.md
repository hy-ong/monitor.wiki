# Changelog

All notable changes to @hy_ong/monitor will be documented in this page.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.0.2] - 2025-10-20

### Fixed

- **Module format compatibility** - Fixed critical bug where package was declared as ES module in package.json but compiled as CommonJS
  - Changed `tsconfig.json` module target from `commonjs` to `ES2020`
  - Added `moduleResolution: "node"` for better import resolution
  - Package now correctly uses ES module syntax (`export` instead of `exports`)

### Changed

- **Improved .gitignore** - Added proper patterns for build outputs and IDE files
  - Added `dist/` to ignore build outputs
  - Updated `node_modules/`, `.idea/`, `.claude/` to use trailing slashes for consistency
  - Build artifacts are no longer committed to git

### Breaking Changes

This version fixes a critical bug from v0.0.1. Users trying to import v0.0.1 would encounter errors like:

```
ReferenceError: exports is not defined in ES module scope
```

If you were using v0.0.1, please update to v0.0.2 for proper ES module support.

---

## [0.0.1] - 2025-10-19

### Added

Initial release - A complete TypeScript implementation of Ruby's Monitor class.

#### Core Features

- **Monitor class** - Main synchronization primitive for mutual exclusion
  - `synchronize(block)` - Automatic lock management
  - `enter()/exit()` - Manual lock control
  - `tryEnter()` - Non-blocking lock attempt
  - `newCond()` - Create condition variables
  - `monLocked()/monOwned()` - Lock state inspection

- **MonitorMixin class** - Mixin for adding monitor functionality to classes
  - All Monitor methods available
  - `extendObject()` - Dynamically add monitor to existing objects
  - Support for class extension via `extends MonitorMixin`

- **ConditionVariable class** - Wait/signal synchronization
  - `wait(timeout?)` - Wait for signal with optional timeout
  - `waitWhile(condition, timeout?)` - Wait while condition is true
  - `waitUntil(condition, timeout?)` - Wait until condition becomes true
  - `signal()` - Wake one waiting context
  - `broadcast()` - Wake all waiting contexts

- **Ruby API compatibility** - All Ruby Monitor method aliases
  - `monEnter()` / `mon_enter`
  - `monExit()` / `mon_exit`
  - `monTryEnter()` / `tryMonEnter()`
  - `monSynchronize()` / `mon_synchronize`
  - `monLocked()` / `mon_locked`
  - `monOwned()` / `mon_owned`

- **Error classes**
  - `MonitorError` - Base error for monitor operations
  - `ThreadError` - Error for thread-safety violations

#### Documentation

- Complete JSDoc comments for all public APIs
- Comprehensive README.md with examples
- 37 unit tests with 100% coverage

#### Package Configuration

- Zero dependencies
- Full TypeScript support with type definitions
- Supports Node.js >= 16.0.0
- Supports Bun >= 1.0.0
- MIT License

### Known Issues

- ⚠️ **Module format bug** - Package uses CommonJS output but declares as ES module (fixed in v0.0.2)

---

## Release Notes

### Migration Guide: v0.0.1 → v0.0.2

No code changes required! Just update the package:

```bash
npm install @hy_ong/monitor@latest
```

The API is identical, only the module format is fixed.

### Future Plans

Potential features for future releases:

- **Timeouts for enter()** - Allow `enter(timeout)` to avoid infinite waits
- **Metrics and monitoring** - Optional lock statistics (wait times, contention, etc.)
- **Async iteration support** - `for await` syntax for condition variables
- **Fairness guarantees** - FIFO lock acquisition
- **Read-write locks** - Separate read/write lock support
- **Recursive monitors** - Support for re-entrant locking

Have a feature request? [Open an issue](https://github.com/hy-ong/monitor/issues)!

---

## Version History

| Version | Date | Status | Notes |
|---------|------|--------|-------|
| 0.0.2 | 2025-10-20 | **Latest** | ES module fix |
| 0.0.1 | 2025-10-19 | Deprecated | Module format bug |

---

## Links

- **npm Package**: [@hy_ong/monitor](https://www.npmjs.com/package/@hy_ong/monitor)
- **GitHub Releases**: [View all releases](https://github.com/hy-ong/monitor/releases)
- **Issues**: [Report bugs or request features](https://github.com/hy-ong/monitor/issues)
