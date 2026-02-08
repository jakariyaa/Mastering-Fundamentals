# TypeScript: Advanced Types (Q49–Q55)

Advanced types help you model real data more precisely.

---

## 49) Mapped types (with example)

Mapped types build new types by looping over keys.

```ts
type Flags<T> = {
  [K in keyof T]: boolean;
};

type Features = { darkMode: string; beta: number };
type FeatureFlags = Flags<Features>;
// { darkMode: boolean; beta: boolean }
```

```js
// JS equivalent is building objects at runtime.
const flags = { darkMode: true, beta: false };
```

---

## 50) Conditional types

Conditional types choose a type based on a condition.

```ts
type IsString<T> = T extends string ? true : false;

type A = IsString<'x'>;  // true
type B = IsString<123>;  // false
```

```js
// JS does conditional logic at runtime, not types.
```

---

## 51) How `infer` works

`infer` lets TS “capture” a type from inside another type.

```ts
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type A = UnwrapPromise<Promise<number>>; // number
type B = UnwrapPromise<string>;          // string
```

---

## 52) `Partial`, `Required`, `Pick`, `Omit`, `Record`

These are common utility types:
- `Partial<T>`: all properties optional
- `Required<T>`: all properties required
- `Pick<T, K>`: keep only keys K
- `Omit<T, K>`: remove keys K
- `Record<K, V>`: object with keys K and values V

```ts
type User = { id: string; name: string; email?: string };

type PatchUser = Partial<User>;
type StrictUser = Required<User>;
type UserPreview = Pick<User, 'id' | 'name'>;
type UserWithoutEmail = Omit<User, 'email'>;
type ById = Record<string, User>;
```

---

## 53) Template literal types

They build string types.

```ts
type EventName = 'click' | 'hover';
type HandlerName = `on${Capitalize<EventName>}`;
// "onClick" | "onHover"
```

---

## 54) `keyof` and `typeof` together

- `typeof` gets the type of a value.
- `keyof` gets the keys of a type.

```ts
const routes = {
  home: '/home',
  about: '/about',
} as const;

type Routes = typeof routes;
type RouteKey = keyof Routes; // "home" | "about"

type RoutePath = Routes[RouteKey]; // "/home" | "/about"
```

---

## 55) Index signature and limitations

Index signatures describe “any string key”.
Limitations:
- Once you allow arbitrary keys, you can lose precision.
- All values must match the index value type.

```ts
type Dictionary = {
  [key: string]: number;
};

const scores: Dictionary = { a: 1, b: 2 };
// scores.c = 'x'; // error
```

```js
const scores = { a: 1, b: 2 };
```

---

## Real-world use case

- Mapped types model form errors: keys match form fields.
- Conditional + infer are used in libraries (React Query, Redux Toolkit) to keep types accurate.
- `keyof/typeof` keep config objects and their types in sync.
