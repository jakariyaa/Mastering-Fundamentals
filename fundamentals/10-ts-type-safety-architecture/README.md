# Type Safety & Architecture (Q56–Q60)

TypeScript reduces *a big class* of bugs, but it doesn’t replace runtime validation.

---

## 56) How TS helps prevent runtime errors

It catches mistakes before running:
- calling methods that don’t exist
- mixing up string/number
- missing properties

```ts
function double(n: number): number {
  return n * 2;
}
// double('2'); // compile-time error
```

```js
function double(n) {
  return n * 2;
}
// double('2') works but returns '22' (bug)
```

---

## 57) Type API responses safely

Best practice: combine TypeScript types *and* runtime validation.
A lightweight approach is to write a type guard.

```ts
type User = { id: string; name: string };

function isUser(x: unknown): x is User {
  return (
    typeof x === 'object' &&
    x !== null &&
    typeof (x as any).id === 'string' &&
    typeof (x as any).name === 'string'
  );
}

async function fetchUser(): Promise<User> {
  const res = await fetch('/api/user');
  const data: unknown = await res.json();
  if (!isUser(data)) throw new Error('Bad user payload');
  return data;
}
```

```js
// JS: you must validate at runtime anyway.
async function fetchUser() {
  const res = await fetch('/api/user');
  const data = await res.json();
  if (!data || typeof data.id !== 'string') throw new Error('Bad payload');
  return data;
}
```

---

## 58) Handle unknown backend data

Rule of thumb:
- treat network data as `unknown`
- validate/transform into your internal type

```ts
type User = { id: string; name: string };
function toUser(x: unknown): User {
  if (typeof x !== 'object' || x === null) throw new Error('not object');
  const o = x as any;
  if (typeof o.id !== 'string' || typeof o.name !== 'string') throw new Error('bad');
  return { id: o.id, name: o.name };
}
```

---

## 59) Discriminated unions

A discriminated union is a union with a shared “tag” field.
It makes branching safe and easy.

```ts
type Loading = { status: 'loading' };
type Success = { status: 'success'; data: string };
type Failure = { status: 'error'; message: string };

type State = Loading | Success | Failure;

function render(state: State): string {
  switch (state.status) {
    case 'loading': return '...';
    case 'success': return state.data;
    case 'error': return state.message;
  }
}
```

```js
// JS does this pattern too, but without compile-time checks.
```

---

## 60) Enforce strict typing in large codebases

Use TS config + conventions:
- enable `"strict": true`
- prefer `unknown` over `any`
- use ESLint rules to block unsafe patterns
- keep types close to boundaries (API, DB, file parsing)

```json
// tsconfig.json (idea)
{ "compilerOptions": { "strict": true, "noImplicitAny": true } }
```

---

## Real-world use case

- Discriminated unions are excellent for UI state (loading/success/error).
- Runtime validation prevents “it compiled but crashed in production” bugs.
- Strict mode pays off most as the team and codebase grow.
