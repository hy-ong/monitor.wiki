# Installation

## Package Manager

### npm

```bash
npm install @hy_ong/monitor
```

### Bun

```bash
bun add @hy_ong/monitor
```

### Yarn

```bash
yarn add @hy_ong/monitor
```

### pnpm

```bash
pnpm add @hy_ong/monitor
```

## Version Requirements

- **Node.js**: >= 16.0.0
- **Bun**: >= 1.0.0
- **TypeScript**: >= 4.0.0 (if using TypeScript)

## Verify Installation

After installation, verify the package is working:

```typescript
import { Monitor } from '@hy_ong/monitor';

const monitor = new Monitor();
console.log('Monitor installed successfully!');
```

## TypeScript Configuration

The package includes TypeScript definitions. No additional `@types` package is needed.

If you're using TypeScript, make sure your `tsconfig.json` has:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ES2020",
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

## Import Styles

### ES Modules (Recommended)

```typescript
import { Monitor, ConditionVariable, MonitorMixin } from '@hy_ong/monitor';
```

### Default Import

```typescript
import Monitor from '@hy_ong/monitor';
```

### Named Imports

```typescript
import { Monitor } from '@hy_ong/monitor';
import { MonitorMixin } from '@hy_ong/monitor';
import { ConditionVariable } from '@hy_ong/monitor';
```

## Package Contents

When you install `@hy_ong/monitor`, you get:

- ✅ Compiled JavaScript (ES2020 modules)
- ✅ TypeScript type definitions (.d.ts files)
- ✅ Zero dependencies
- ✅ Tree-shakeable exports

## Troubleshooting

### Module Not Found Error

If you see `Cannot find module '@hy_ong/monitor'`:

1. Check that the package is installed:
   ```bash
   npm list @hy_ong/monitor
   ```

2. Try reinstalling:
   ```bash
   npm install --force @hy_ong/monitor
   ```

3. Clear your build cache:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

### TypeScript Errors

If TypeScript can't find the types:

1. Make sure `moduleResolution` is set to `"node"` in `tsconfig.json`
2. Restart your TypeScript language server (in VS Code: Cmd+Shift+P → "TypeScript: Restart TS Server")

### ES Module Issues

If you see errors about ES modules:

1. Make sure your `package.json` has `"type": "module"`
2. Or use `.mjs` file extension
3. Or configure your bundler to handle ES modules

## Next Steps

- Read the [API Reference](API-Reference)
- Check out [Examples](Examples)
- Learn about [common patterns](Examples#common-patterns)
