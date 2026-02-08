# Asynchronous JavaScript (Q19–Q25)

Async code lets your app keep responding while waiting for network, timers, or disk.

---

## 19) Promise states and chaining

A Promise has states:
- **pending** → **fulfilled** (has a value) OR **rejected** (has an error)
Chaining with `.then()` returns a new Promise and passes values forward.

```js
const p = Promise.resolve(1)
  .then((n) => n + 1)
  .then((n) => { throw new Error('boom'); })
  .catch((err) => `handled: ${err.message}`);

p.then(console.log);
```

```ts
const p: Promise<string> = Promise.resolve(1)
  .then((n) => n + 1)
  .then(() => { throw new Error('boom'); })
  .catch((err: unknown) => `handled: ${(err as Error).message}`);
```

---

## 20) `async/await` vs Promises internally

`async/await` is syntax sugar:
- `async function` returns a Promise.
- `await` pauses the function and resumes later via a microtask.

```js
async function getNumber() {
  return 42; // becomes Promise.resolve(42)
}
getNumber().then(console.log);
```

```ts
async function getNumber(): Promise<number> {
  return 42;
}
```

---

## 21) What if you don’t `await` an async function?

If you call an async function and don’t await it:
- it starts running
- you immediately get a Promise back
- errors can become **unhandled rejections** if you never handle them

```js
async function risky() {
  throw new Error('fail');
}

// Not awaited and not caught:
risky();

// Better:
void risky().catch((e) => console.log('handled', e.message));
```

```ts
async function risky(): Promise<void> {
  throw new Error('fail');
}
void risky().catch((e: unknown) => console.log('handled'));
```

---

## 22) Implement `Promise.all()` manually (simple)

`Promise.all` resolves when all succeed, rejects fast when one fails.

```js
function all(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let remaining = promises.length;
    if (remaining === 0) resolve([]);

    promises.forEach((p, i) => {
      Promise.resolve(p)
        .then((value) => {
          results[i] = value;
          remaining -= 1;
          if (remaining === 0) resolve(results);
        })
        .catch(reject);
    });
  });
}

all([Promise.resolve(1), 2]).then(console.log);
```

```ts
function all<T>(promises: Array<Promise<T> | T>): Promise<T[]> {
  return new Promise((resolve, reject) => {
    const results: T[] = [];
    let remaining = promises.length;
    if (remaining === 0) resolve([]);

    promises.forEach((p, i) => {
      Promise.resolve(p)
        .then((value) => {
          results[i] = value;
          remaining -= 1;
          if (remaining === 0) resolve(results);
        })
        .catch(reject);
    });
  });
}
```

---

## 23) `all` vs `allSettled` vs `race` vs `any`

- `all`: all must fulfill; rejects on first rejection.
- `allSettled`: waits for all; gives `{status, value|reason}` for each.
- `race`: settles with the first settled (fulfilled or rejected).
- `any`: first fulfilled wins; rejects only if all reject.

```js
Promise.allSettled([Promise.resolve(1), Promise.reject('x')]).then(console.log);
```

```ts
Promise.any([Promise.reject('x'), Promise.resolve(2)]).then(console.log);
```

---

## 24) Concurrent async requests with limits

A simple pattern: start up to `limit` tasks; when one finishes, start the next.

```js
async function mapWithLimit(items, limit, mapper) {
  const results = [];
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < items.length) {
      const i = nextIndex++;
      results[i] = await mapper(items[i], i);
    }
  }

  const workers = Array.from({ length: Math.min(limit, items.length) }, worker);
  await Promise.all(workers);
  return results;
}
```

```ts
async function mapWithLimit<T, R>(
  items: T[],
  limit: number,
  mapper: (item: T, index: number) => Promise<R>
): Promise<R[]> {
  const results: R[] = [];
  let nextIndex = 0;

  async function worker(): Promise<void> {
    while (nextIndex < items.length) {
      const i = nextIndex++;
      results[i] = await mapper(items[i], i);
    }
  }

  const workers = Array.from({ length: Math.min(limit, items.length) }, () => worker());
  await Promise.all(workers);
  return results;
}
```

---

## 25) Callback hell and modern solutions

Callback hell is deeply nested callbacks that are hard to read and handle errors in.
Modern solutions:
- Promises + chaining
- `async/await`
- small functions (composition)

```js
// Callback style (nested)
readFile('a', (err, a) => {
  if (err) return;
  readFile('b', (err2, b) => {
    if (err2) return;
    console.log(a + b);
  });
});

// Promise/await style (flat)
async function run() {
  const [a, b] = await Promise.all([readFileP('a'), readFileP('b')]);
  console.log(a + b);
}
```

```ts
async function run(): Promise<void> {
  const [a, b] = await Promise.all([readFileP('a'), readFileP('b')]);
  console.log(a + b);
}
```

---

## Real-world use case

- Concurrency limits prevent rate-limits (APIs) and keep UIs responsive.
- Understanding `any/race` helps with “fastest mirror wins” and “timeout” patterns.
