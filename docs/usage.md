# Usage Guide for example-ts

`example-ts` exports two small helpers from its entry point.

## `greet`

```typescript
import { greet } from "example-ts";

greet("Ada"); // "Hello, Ada!"
```

## `add`

```typescript
import { add } from "example-ts";

add(1, 2); // 3
add(-1, 1); // 0
```

## Run as a script

```bash
pnpm build
node dist/index.mjs
```

Running `dist/index.mjs` directly prints `Hello, world!`.
