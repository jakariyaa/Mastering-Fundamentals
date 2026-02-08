# Performance & Memory (Q26–Q30)

This section is about writing code that stays fast and doesn’t “silently” grow in memory.

---

## 26) What causes memory leaks in JavaScript?

Common leak sources:
- Long-lived references (global arrays/maps that keep growing)
- Event listeners not removed
- Timers/intervals not cleared
- Caches with no eviction
- Detached DOM nodes still referenced by JS

```js
// Leak-ish: never stops, keeps closure alive
const id = setInterval(() => {
  // work...
}, 1000);

// Fix
clearInterval(id);
```

```ts
const id: ReturnType<typeof setInterval> = setInterval(() => {}, 1000);
clearInterval(id);
```

---

## 27) Garbage collection (mark-and-sweep)

In simple terms:
1) The engine starts from “roots” (global object, current stack, etc.)
2) Marks everything reachable from roots
3) Sweeps (frees) anything unmarked

You don’t manually free memory, but you *can* stop memory from being freed by keeping references.

```js
let big = new Array(1e6).fill('x');
// If nothing else references it, setting to null allows GC later.
big = null;
```

```ts
let big: string[] | null = new Array(1e6).fill('x');
big = null;
```

---

## 28) Debounce vs throttle

- **Debounce**: run after the user stops triggering for N ms.
  - Good for search input, resize end.
- **Throttle**: run at most once every N ms.
  - Good for scroll, mousemove.

```js
function debounce(fn, wait) {
  let t;
  return (...args) => {
    clearTimeout(t);
    t = setTimeout(() => fn(...args), wait);
  };
}

function throttle(fn, wait) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn(...args);
    }
  };
}
```

```ts
function debounce<T extends (...args: any[]) => void>(fn: T, wait: number): T {
  let t: ReturnType<typeof setTimeout> | undefined;
  return ((...args: Parameters<T>) => {
    if (t) clearTimeout(t);
    t = setTimeout(() => fn(...args), wait);
  }) as T;
}
```

---

## 29) How do browsers optimize JS execution?

High-level ideas (no need to memorize engine internals):
- **JIT compilation**: hot code becomes machine code.
- **Inline caches**: repeated property lookups become faster when shapes are stable.
- **Hidden classes / shapes**: objects with consistent properties are faster.
Practical tip: keep object shapes consistent (don’t add random fields later in hot paths).

```js
// Prefer consistent shapes
function makeUser(name) {
  return { name, isAdmin: false };
}
```

```ts
type User = { name: string; isAdmin: boolean };
function makeUser(name: string): User {
  return { name, isAdmin: false };
}
```

---

## 30) When to use Web Workers

Use Web Workers when CPU-heavy work would block the UI thread:
- image processing
- large parsing
- data crunching (sorting huge lists)

Main thread ↔ worker communicates via messages.

```js
// main.js
const worker = new Worker('worker.js');
worker.postMessage({ numbers: [3, 1, 2] });
worker.onmessage = (e) => console.log('sorted', e.data);
```

```js
// worker.js
self.onmessage = (e) => {
  const sorted = e.data.numbers.slice().sort((a, b) => a - b);
  self.postMessage(sorted);
};
```

```ts
// In TS you’d usually have separate build setup for worker typing.
// The runtime model is the same: postMessage/onmessage.
```

---

## Real-world use case

- Debounce search input to avoid spamming your API.
- Throttle scroll handlers to keep animations smooth.
- Move expensive work into a Web Worker to keep the UI responsive.
