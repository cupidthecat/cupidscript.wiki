# Control Flow

## Blocks

Blocks are `{ ... }` and appear in:

* function bodies
* `if` / `else`
* `while`

A block contains a sequence of statements.

## `if` / `else`

Syntax:

```c
if (cond) { 
  // then
} else {
  // else
}
```

Notes:

* Parentheses are required: `if ( ... )`
* `else` block is optional

## `while`

Syntax:

```c
while (cond) {
  // body
}
```

Notes:

* Parentheses are required: `while ( ... )`
* Condition is re-evaluated each iteration

## `for...in`

Syntax:

```c
for name in iterable {
  // body
}
```

Iterates over:

* Lists: iterates over elements
* Maps: iterates over keys (use `keys(m)`, `values(m)`, or `items(m)`)

Example:

```c
let xs = [10, 20, 30];
for x in xs {
  print(x);
}

let m = {"a": 1, "b": 2};
for pair in items(m) {
  print(pair[0], "=", pair[1]);
}
```

## `return`

Syntax:

```c
return;
return expr;
```

Return can appear inside any block; it returns from the current function call.

## `break` / `continue`

* `break;` exits the innermost loop
* `continue;` skips to the next iteration

Valid in `while` and `for...in` loops.

Example:

```c
while (true) {
  let x = pop(xs);
  if (x == nil) { break; }
  if (x < 0) { continue; }
  print(x);
}
```

## Ternary Expression

Syntax:

```c
cond ? then_val : else_val
```

Evaluates `cond`. If truthy, returns `then_val`, otherwise `else_val`.

Example:

```c
let max = a > b ? a : b;
```

## Exception Handling

### `throw`

Syntax:

```c
throw expr;
```

Throws an exception. The value can be any type (commonly a string or map).

Example:

```c
if (x < 0) {
  throw "negative value not allowed";
}

throw {"msg": "error", "code": 404};
```

### `try / catch`

Syntax:

```c
try {
  // code that might throw
} catch (e) {
  // handle exception
}
```

If code in the `try` block throws, execution jumps to the `catch` block with the thrown value in variable `e`.

Example:

```c
try {
  do_risky_operation();
} catch (e) {
  print("Error:", e);
}
```
