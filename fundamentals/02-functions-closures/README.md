# Functions & Closures (Q8–Q13)

Functions are values in JavaScript. Closures are the reason “functions can remember”.

---

## 8) What is a closure? When can it leak memory?

A **closure** is a function plus the variables it can still access from outer scopes.
That’s useful—but if the closure is kept alive accidentally, it can keep large data alive too.

```js
function makeCounter() {
  let count = 0; // kept alive by the returned function
  return function inc() {
    count += 1;
    return count;
  };
}
const c = makeCounter();
console.log(c());
console.log(c());
```

```ts
function makeCounter(): () => number {
  let count = 0;
  return () => {
    count += 1;
    return count;
  };
}
```

Leak pattern example (keeps big array alive):
```js
let handlers = [];
function register() {
  const big = new Array(1e6).fill('x');
  handlers.push(() => big.length); // big is now retained
}
```

---

## 9) Function declaration vs function expression

- **Declaration**: `function f() {}` (hoisted with body).
- **Expression**: `const f = function () {}` or arrow (variable rules apply).

```js
sayHi();
function sayHi() {
  console.log('hi');
}

// sayBye(); // ReferenceError/TypeError depending on var/let/const
const sayBye = function () {
  console.log('bye');
};
```

```ts
function sayHi(): void {
  console.log('hi');
}
const sayBye = (): void => {
  console.log('bye');
};
```

---

## 10) How `this` behaves

`this` is not “where the function is written”; it depends on **how it’s called**.
- Normal function: `this` is set by the call site (`obj.method()` → `obj`).
- Arrow function: `this` is captured from the outer scope (lexical `this`).
- Event handlers: in browser DOM, `this` is often the element for non-arrow handlers.

```js
const obj = {
  name: 'Ada',
  normal() { return this.name; },
  arrow: () => this, // in modules, this is usually undefined
};
console.log(obj.normal());

const detached = obj.normal;
console.log(detached()); // undefined (or global in sloppy mode)
```

```ts
const obj = {
  name: 'Ada',
  normal(): string {
    return this.name;
  },
};

const detached: () => string = obj.normal;
// detached(); // runtime may be undefined because `this` is lost
```

---

## 11) `bind`, `call`, `apply`

They all set `this` explicitly.
- `call(thisArg, a, b)` passes args one-by-one.
- `apply(thisArg, [a, b])` passes args as an array.
- `bind(thisArg)` returns a new function with fixed `this` (and optionally args).

```js
function greet(city) {
  return `${this.name} in ${city}`;
}
const person = { name: 'Lin' };

console.log(greet.call(person, 'Tokyo'));
console.log(greet.apply(person, ['Paris']));

const bound = greet.bind(person);
console.log(bound('Berlin'));
```

```ts
function greet(this: { name: string }, city: string): string {
  return `${this.name} in ${city}`;
}
const person = { name: 'Lin' };
const bound = greet.bind(person);
bound('Berlin');
```

---

## 12) Currying

Currying turns a function that takes many arguments into a chain of functions taking one argument at a time.
It’s useful for building reusable, “pre-configured” functions.

```js
const add = (a) => (b) => a + b;
const add10 = add(10);
console.log(add10(5)); // 15
```

```ts
const add = (a: number) => (b: number): number => a + b;
const add10 = add(10);
```

---

## 13) Function composition

Composition means: build small functions and pipe data through them.

```js
const trim = (s) => s.trim();
const lower = (s) => s.toLowerCase();
const exclaim = (s) => `${s}!`;

const compose = (f, g) => (x) => f(g(x));
const shout = compose(exclaim, compose(lower, trim));
console.log(shout('  Hello  '));
```

```ts
const compose = <A, B, C>(f: (b: B) => C, g: (a: A) => B) => (a: A): C => f(g(a));
```

---

## Real-world use case

- Closures power React hooks, memoized selectors, and “private state” in modules.
- `bind/call/apply` show up when integrating class methods with callbacks (e.g., event listeners).
- Currying/composition are common in validation, formatting, and functional utilities.
