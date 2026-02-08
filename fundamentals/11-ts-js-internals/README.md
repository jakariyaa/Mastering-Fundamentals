# TS + JS Internals (Q61–Q65)

This section explains what TypeScript does (and does not do) when it compiles.

---

## 61) How does TypeScript compile to JavaScript?

TypeScript:
- removes types
- downlevels syntax if needed (depending on `target`)
- can output ESM or CommonJS depending on config

```ts
// input.ts
export function add(a: number, b: number): number {
  return a + b;
}
```

```js
// output.js (conceptually)
export function add(a, b) {
  return a + b;
}
```

---

## 62) What happens to types at runtime?

Types do not exist at runtime.
That’s why you still need runtime checks for unknown data.

```ts
type User = { id: string };
// At runtime, this is just an object.
const u = { id: '1' } as User;
```

---

## 63) How does TS handle DOM typing?

TypeScript ships with DOM type definitions (for browsers).
They describe things like `document`, `HTMLElement`, events, etc.

```ts
const btn = document.querySelector('button');
if (btn) {
  btn.addEventListener('click', (e) => {
    console.log((e.target as HTMLElement).tagName);
  });
}
```

```js
const btn = document.querySelector('button');
btn?.addEventListener('click', (e) => console.log(e.target.tagName));
```

---

## 64) ESM vs CommonJS in TS projects

- **ESM**: `import/export` (modern standard)
- **CommonJS**: `require/module.exports` (older Node style)

```ts
// ESM
import { readFile } from 'node:fs/promises';
export const x = 1;
```

```js
// CommonJS
const { readFile } = require('fs/promises');
module.exports = { x: 1 };
```

---

## 65) Typing third-party libraries without types

Options:
- install community types: `@types/<package>`
- write a minimal `declare module` shim
- add real types over time as you use more of the library

```ts
// types/some-lib.d.ts
declare module 'some-lib' {
  export function doThing(input: string): string;
}
```

---

## Real-world use case

- Knowing “types are erased” helps you avoid relying on TS for runtime validation.
- Understanding ESM/CJS prevents build and import/export headaches.
- Writing minimal `.d.ts` shims is a practical way to adopt TS gradually.
