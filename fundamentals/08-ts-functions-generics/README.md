# TypeScript: Functions & Generics (Q44–Q48)

Generics let you write reusable functions while keeping type safety.

---

## 44) Generic constraints

Constraints limit what a generic type can be.
Example: “T must have an `id` string”.

```ts
function getId<T extends { id: string }>(value: T): string {
  return value.id;
}
getId({ id: 'abc', name: 'Ada' });
```

```js
// JS does this with runtime checks (or just assumes).
function getId(value) {
  return value.id;
}
```

---

## 45) How TS infers generics in functions

TS often infers `T` from your arguments.

```ts
function wrap<T>(value: T): { value: T } {
  return { value };
}

const a = wrap(123);      // T inferred as number
const b = wrap('hello');  // T inferred as string
```

```js
function wrap(value) {
  return { value };
}
```

---

## 46) Function overloads

Overloads let one function have multiple call signatures.
Use them when return type depends on input type.

```ts
function parse(input: string): number;
function parse(input: number): number;
function parse(input: string | number): number {
  return typeof input === 'string' ? Number(input) : input;
}

const n1 = parse('42');
const n2 = parse(42);
```

```js
function parse(input) {
  return typeof input === 'string' ? Number(input) : input;
}
```

---

## 47) `void` vs `never` return types

- `void`: function returns nothing meaningful.
- `never`: function doesn’t finish normally (throws or infinite loop).

```ts
function log(msg: string): void {
  console.log(msg);
}

function crash(msg: string): never {
  throw new Error(msg);
}
```

```js
function log(msg) { console.log(msg); }
function crash(msg) { throw new Error(msg); }
```

---

## 48) Default generic type

A generic can have a default if not provided.

```ts
type ApiResult<T = unknown> = { ok: boolean; data: T };

const r1: ApiResult = { ok: true, data: { any: 'thing' } }; // T = unknown
const r2: ApiResult<string> = { ok: true, data: 'hi' };
```

```js
// No generic defaults in JS; you document expectations instead.
```

---

## Real-world use case

- Generic constraints are common in utilities like `sortByKey<T extends { id: string }>()`.
- Overloads are useful for libraries that accept multiple input formats.
- Default generics make APIs easier for beginners while staying safe (`unknown`).
