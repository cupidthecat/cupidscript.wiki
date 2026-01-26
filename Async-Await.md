# Async / Await

CupidScript supports `async` functions and the `await` operator. In the current VM, async execution is **synchronous**: `await` simply evaluates the expression immediately. This provides syntax compatibility and leaves room for future asynchronous runtimes.

## Async Functions

```c
async fn add(a, b) {
  return a + b;
}

let v = await add(2, 3); // 5
```

Async function literals are also supported:

```c
let twice = async fn(x) { return x * 2; };
print(await twice(4)); // 8
```

## Await Operator

`await expr` evaluates `expr` and returns its result.

```c
let v = await (1 + 2); // 3
```

## Notes

* `await` can be used with any expression.
* Async functions currently run immediately and return their values directly.
* Future runtimes may introduce true asynchronous scheduling without changing syntax.
