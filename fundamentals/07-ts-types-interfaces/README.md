# TypeScript: Types & Interfaces (Q37–Q43)

TypeScript adds **compile-time** checks. It doesn’t change JavaScript runtime behavior.

---

## 37) `type` vs `interface`

Both describe object shapes.
- `interface`: great for object shapes and declaration merging.
- `type`: more flexible (unions, intersections, mapped types).

```js
// JS has no types, but we still design around “shapes”.
function printUser(user) {
  console.log(user.name);
}
printUser({ name: 'Ada' });
```

```ts
interface UserI { name: string }
type UserT = { name: string };

function printUser(user: UserI): void {
  console.log(user.name);
}
```

---

## 38) Union vs intersection types

- Union `A | B`: value is A **or** B.
- Intersection `A & B`: value is A **and** B at the same time.

```ts
type FromApi = { id: string };
type WithTimestamp = { createdAt: Date };

type Either = string | number;
type Both = FromApi & WithTimestamp;

const x: Either = Math.random() > 0.5 ? 'a' : 1;
const y: Both = { id: '1', createdAt: new Date() };
```

```js
// JS equivalent is runtime checks
const x = Math.random() > 0.5 ? 'a' : 1;
if (typeof x === 'string') console.log(x.toUpperCase());
```

---

## 39) Type inference

TS can often figure out types from values.

```ts
const n = 123; // inferred as number
const names = ['a', 'b']; // string[]
```

```js
// JS also “infers” at runtime, but it can't warn you ahead of time.
const n = 123;
```

---

## 40) Optional chaining and nullish coalescing

- `?.` safely accesses when a value might be null/undefined.
- `??` uses a default only for null/undefined (not for 0/false/'').

```js
const user = null;
console.log(user?.name); // undefined
console.log(user?.name ?? 'Anonymous');
```

```ts
type User = { name: string };
const user: User | null = null;
const name = user?.name ?? 'Anonymous';
```

---

## 41) `any` vs `unknown` vs `never`

- `any`: turns off type checking (unsafe).
- `unknown`: you must narrow before using (safer).
- `never`: a value that can’t happen (useful in exhaustive checks).

```ts
let a: any = 1;
a.toFixed(); // allowed

let u: unknown = 1;
// u.toFixed(); // error until we narrow
if (typeof u === 'number') u.toFixed();

function fail(msg: string): never {
  throw new Error(msg);
}
```

```js
function fail(msg) {
  throw new Error(msg);
}
```

---

## 42) Structural typing

TS checks *shape*, not “class name”.
If it looks like a duck, it’s a duck.

```ts
type Point = { x: number; y: number };
const p = { x: 1, y: 2, extra: true };
const q: Point = p; // ok
```

```js
// JS naturally works by shape too.
function length(point) {
  return Math.hypot(point.x, point.y);
}
length({ x: 1, y: 2 });
```

---

## 43) `readonly` and enforcement

`readonly` is enforced by TypeScript at compile time.
At runtime, it’s still a normal object unless you freeze it.

```ts
type Config = { readonly apiUrl: string };
const c: Config = { apiUrl: 'https://example.com' };
// c.apiUrl = 'x'; // TS error
```

```js
const c = Object.freeze({ apiUrl: 'https://example.com' });
// c.apiUrl = 'x'; // runtime fails/ignored
```

---

## Real-world use case

- Use `unknown` for data from the network, then validate/narrow.
- Use unions for “state machines” (loading/success/error) and UI variants.
- Use `readonly` for config and constants shared across modules.
