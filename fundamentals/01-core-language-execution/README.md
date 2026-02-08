# Core Language & Execution (Q1–Q7)

These topics explain *how JavaScript runs your code* (before you even get to frameworks).

---

## 1) Hoisting (var, let, const, functions)

Hoisting means: during compilation, declarations are registered before code runs.
- `var`: name is hoisted **and initialized to `undefined`**.
- `let`/`const`: name is hoisted but **not initialized** (TDZ) until its line executes.
- `function` declarations: the whole function is hoisted.
- `function` expressions: only the variable rule applies (e.g., `var f = ...`).

```js
console.log(a); // undefined (var is initialized)
var a = 1;

try {
  console.log(b); // ReferenceError (TDZ)
} catch (e) {
  console.log('b:', e.name);
}
let b = 2;

hoisted(); // works
function hoisted() {
  return 'ok';
}

try {
  notHoisted(); // TypeError: notHoisted is not a function
} catch (e) {
  console.log('notHoisted:', e.name);
}
var notHoisted = function () {
  return 'nope';
};
```

```ts
// TS compiles to JS; hoisting behavior is the same at runtime.
// But TS may warn you earlier depending on config.

function hoisted() {
  return 'ok' as const;
}

const result = hoisted();
```

---

## 2) Temporal Dead Zone (TDZ)

The TDZ is the time between entering a scope and the `let/const` declaration line.
It exists to prevent reading a variable **before it is intentionally initialized**.

```js
{
  // TDZ for x starts here
  try {
    console.log(x);
  } catch (e) {
    console.log(e.name); // ReferenceError
  }
  const x = 123;
  console.log(x); // 123
}
```

```ts
{
  // Same runtime rule.
  const x = 123;
  // console.log(y); // would throw at runtime if y were let/const declared later
}
```

---

## 3) Execution Context (high-level)

When JS runs a function, it creates an **execution context** containing:
- the current `this` value
- local variables/parameters
- a link to outer scopes (lexical environment)

```js
function outer() {
  const x = 'outer';
  function inner() {
    const y = 'inner';
    return `${x} + ${y}`;
  }
  return inner();
}
console.log(outer());
```

```ts
function outer(): string {
  const x = 'outer';
  function inner(): string {
    const y = 'inner';
    return `${x} + ${y}`;
  }
  return inner();
}
```

---

## 4) Call stack vs task queue vs microtask queue

- **Call stack**: runs synchronous code (one function call at a time).
- **Task queue (macrotasks)**: timers, DOM events, I/O callbacks.
- **Microtask queue**: Promise reactions (`.then`, `await` continuations), `queueMicrotask`.
Microtasks run **after the current stack finishes** and **before** the next task.

```js
console.log('A');
setTimeout(() => console.log('task'), 0);
Promise.resolve().then(() => console.log('microtask'));
console.log('B');
// Order: A, B, microtask, task
```

```ts
console.log('A');
setTimeout(() => console.log('task'), 0);
Promise.resolve().then(() => console.log('microtask'));
console.log('B');
```

---

## 5) Why Promises “beat” setTimeout

Promises schedule microtasks; `setTimeout` schedules tasks.
Microtasks are drained first, so Promise callbacks run earlier.

```js
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
// promise then timeout
```

```ts
async function demo() {
  setTimeout(() => console.log('timeout'), 0);
  await Promise.resolve();
  console.log('after await');
}
void demo();
```

---

## 6) Lexical scoping

Lexical scope means: a function can access variables where it was **defined**, not where it’s called.

```js
const name = 'global';
function greet() {
  return `hi ${name}`; // reads from where greet is defined
}
function run() {
  const name = 'local';
  return greet();
}
console.log(run()); // "hi global"
```

```ts
const name = 'global';
function greet(): string {
  return `hi ${name}`;
}
```

---

## 7) Undeclared variable vs `undefined`

- **Undeclared**: no binding exists → `ReferenceError` when accessed.
- **`undefined`**: binding exists, value is missing/unset.

```js
let hasBindingButNoValue;
console.log(hasBindingButNoValue); // undefined

try {
  console.log(noSuchVariable);
} catch (e) {
  console.log(e.name); // ReferenceError
}
```

```ts
let hasBindingButNoValue: string | undefined;
console.log(hasBindingButNoValue); // undefined

// console.log(noSuchVariable); // TS error: cannot find name
```

---

## Real-world use case

- Debugging “why is this `undefined`?” usually comes down to hoisting/TDZ or event-loop timing.
- Understanding microtasks helps prevent race conditions in UI updates and loading states.
