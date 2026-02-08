# Objects & Prototypes (Q14–Q18)

Objects are key/value maps. Prototypes explain “inheritance” in JavaScript.

---

## 14) Prototype chaining

Every object can have a prototype (another object).
When you read `obj.x`, JS looks:
1) on `obj`
2) then on `obj.__proto__` (prototype)
3) then up the chain until `null`

```js
const animal = { eats: true };
const dog = Object.create(animal);
dog.barks = true;

console.log(dog.eats);  // true (from prototype)
console.log(dog.barks); // true (own property)
```

```ts
const animal = { eats: true };
const dog = Object.create(animal) as { barks?: boolean } & typeof animal;
dog.barks = true;
```

---

## 15) `Object.create()` vs class-based inheritance

- `Object.create(proto)` makes a new object with `proto` as its prototype.
- `class` creates a constructor function + methods on `Class.prototype`.
Both end up using prototypes; `class` is nicer syntax for many apps.

```js
const proto = { kind: 'base' };
const o = Object.create(proto);
console.log(Object.getPrototypeOf(o) === proto);

class User {
  constructor(name) { this.name = name; }
  greet() { return `hi ${this.name}`; }
}
const u = new User('Sam');
console.log(u.greet());
```

```ts
class User {
  constructor(public name: string) {}
  greet(): string { return `hi ${this.name}`; }
}
```

---

## 16) Property lookup rules (practical)

Lookup uses the prototype chain.
- Reads traverse the chain.
- Writes usually create/overwrite an **own property** (unless it’s a setter or non-writable).

```js
const base = { x: 1 };
const obj = Object.create(base);
console.log(obj.x); // 1
obj.x = 2;
console.log(obj.x); // 2 (own)
console.log(base.x); // 1 (unchanged)
```

```ts
const base = { x: 1 };
const obj = Object.create(base) as { x: number };
obj.x = 2;
```

---

## 17) Shallow copy vs deep copy

- **Shallow copy** copies only the top level (nested objects are shared).
- **Deep copy** duplicates nested structures too.

```js
const original = { user: { name: 'Ada' } };
const shallow = { ...original };
shallow.user.name = 'Changed';
console.log(original.user.name); // Changed (shared nested object)

// Deep copy (modern):
const deep = structuredClone(original);
deep.user.name = 'Deep';
console.log(original.user.name); // Changed (not affected by deep change)
```

```ts
type Data = { user: { name: string } };
const original: Data = { user: { name: 'Ada' } };
const deep: Data = structuredClone(original);
```

---

## 18) `Object.freeze()` vs `Object.seal()`

- `seal`: prevents adding/removing properties, but existing writable properties can still change.
- `freeze`: like seal **plus** makes existing data properties non-writable.
Note: both are **shallow** (nested objects are not automatically frozen).

```js
const a = { x: 1 };
Object.seal(a);
a.x = 2;          // ok
// a.y = 3;       // fails (strict mode) / ignored

const b = { x: 1 };
Object.freeze(b);
// b.x = 2;       // fails (strict mode) / ignored
```

```ts
const frozen = Object.freeze({ x: 1 as const });
// frozen.x = 2; // TS error + runtime protection
```

---

## Real-world use case

- Prototypes explain why `arr.map` works (methods live on `Array.prototype`).
- Shallow vs deep copy is a common bug source in state management.
- `freeze` is useful for “configuration objects” you never want mutated.
