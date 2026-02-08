# High-Signal Real-World Questions (Q66–Q70)

These are design questions: you’re balancing correctness, developer experience, and maintainability.

---

## 66) Design a type-safe form system

Goals:
- form state typed by a schema
- field names limited to known keys
- validation produces typed errors

A simple approach:
- `TValues` for values
- `errors` as `{ [K in keyof TValues]?: string }`
- `setValue<K extends keyof TValues>(key: K, value: TValues[K])`

```ts
type Errors<T> = { [K in keyof T]?: string };

type Form<T> = {
  values: T;
  errors: Errors<T>;
  setValue: <K extends keyof T>(key: K, value: T[K]) => void;
};

function createForm<T>(initial: T): Form<T> {
  return {
    values: initial,
    errors: {},
    setValue(key, value) {
      (this.values as any)[key] = value;
    },
  };
}

const form = createForm({ email: '', age: 0 });
form.setValue('age', 42);
// form.setValue('age', 'old'); // TS error
```

```js
// JS version is similar but has no compile-time safety.
function createForm(initial) {
  return { values: initial, errors: {}, setValue(key, value) { this.values[key] = value; } };
}
```

---

## 67) Shared types between frontend and backend

Options:
- Monorepo with a shared `types` package.
- Generate types from a single source (OpenAPI, GraphQL schema).
- Keep boundary types separate and map them into UI/domain types.

```ts
// shared/types.ts
export type UserDTO = { id: string; name: string };
```

```js
// JS: you can share runtime validators instead of types.
```

---

## 68) Refactor a large JS project to TypeScript

Practical incremental path:
1) Turn on TS in “allow JS” mode
2) Convert leaf files first (utilities)
3) Add types at boundaries (API, DB)
4) Tighten settings over time (move toward `strict`)

```json
// tsconfig idea
{ "compilerOptions": { "allowJs": true, "checkJs": false, "strict": false } }
```

---

## 69) Backward compatibility in TS APIs

Tips:
- avoid breaking type changes (don’t remove fields lightly)
- add new fields as optional first
- use overloads or unions to support old + new inputs
- version your public API when changes are unavoidable

```ts
// v1 accepted string
function setId(id: string): void;
// v2 accepts string or object
function setId(id: string | { id: string }): void;
function setId(id: string | { id: string }): void {
  const normalized = typeof id === 'string' ? id : id.id;
  console.log(normalized);
}
```

---

## 70) Trade-offs TypeScript introduces

Pros:
- safer refactors
- better autocomplete/docs
- fewer type-related bugs

Trade-offs:
- build step and config
- learning curve
- types can get complex if over-modeled
- still need runtime validation for unknown data

---

## Real-world use case

- A typed form system prevents “wrong field name” bugs and makes refactors safer.
- Shared types reduce drift between API and UI.
- Backward compatibility matters for libraries and teams with multiple deployed versions.
