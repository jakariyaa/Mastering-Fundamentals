# Advanced JS Concepts (Q31–Q36)

These are “power tools” that become important as apps grow.

---

## 31) Immutability and why it matters

Immutability means you don’t change existing objects; you create new ones.
Benefits:
- fewer surprise side effects
- easier change detection (important for UI rendering)

```js
const state1 = { count: 0 };
const state2 = { ...state1, count: state1.count + 1 };
```

```ts
type State = { count: number };
const state1: State = { count: 0 };
const state2: State = { ...state1, count: state1.count + 1 };
```

---

## 32) Pure functions

A pure function:
- same inputs → same output
- no side effects (no mutation, no I/O, no time/random)

```js
const add = (a, b) => a + b; // pure

let total = 0;
const addToTotal = (n) => (total += n); // not pure (changes outside state)
```

```ts
const add = (a: number, b: number): number => a + b;
```

---

## 33) Monolithic vs modular JS architecture

- **Monolithic**: one big codebase/module with tight coupling.
- **Modular**: separated modules with clear boundaries (by feature or layer).
Modular code is easier to test, replace, and understand.

```js
// Modular idea: small file exports
export function formatPrice(cents) {
  return `$${(cents / 100).toFixed(2)}`;
}
```

```ts
export function formatPrice(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```

---

## 34) Event delegation

Instead of attaching listeners to many children, attach one to a parent.
It works because events “bubble” up.

```js
// HTML: <ul id="list"><li data-id="1">Item</li>...</ul>
document.getElementById('list').addEventListener('click', (e) => {
  const li = e.target.closest('li');
  if (!li) return;
  console.log('clicked item', li.dataset.id);
});
```

```ts
const list = document.getElementById('list');
list?.addEventListener('click', (e) => {
  const target = e.target as HTMLElement;
  const li = target.closest('li');
  if (!li) return;
  console.log(li.dataset.id);
});
```

---

## 35) Symbols and use cases

A `Symbol` is a unique key (even if descriptions match).
Use cases:
- avoid name collisions on objects
- “private-ish” properties (not truly private, but harder to clash)

```js
const ID = Symbol('id');
const user = { name: 'Ava', [ID]: 123 };
console.log(Object.keys(user)); // ["name"] (symbol key not included)
```

```ts
const ID: unique symbol = Symbol('id');
type User = { name: string; [ID]: number };
const user: User = { name: 'Ava', [ID]: 123 };
```

---

## 36) Proxy: how it works and when to use

A `Proxy` wraps an object and lets you intercept operations like get/set.
Good for:
- validation
- logging
- reactive systems (state tracking)

```js
const user = { name: 'Sam', age: 20 };
const guarded = new Proxy(user, {
  set(target, prop, value) {
    if (prop === 'age' && typeof value !== 'number') {
      throw new TypeError('age must be a number');
    }
    target[prop] = value;
    return true;
  },
});

guarded.age = 21;
// guarded.age = 'old'; // throws
```

```ts
type User = { name: string; age: number };
const user: User = { name: 'Sam', age: 20 };
const guarded = new Proxy(user, {
  set(target, prop: keyof User, value: User[keyof User]) {
    (target as any)[prop] = value;
    return true;
  },
});
```

---

## Real-world use case

- Immutability + pure functions make UI state predictable.
- Event delegation is key for large lists (performance).
- Proxy is used in frameworks/tools that track state reads/writes.
