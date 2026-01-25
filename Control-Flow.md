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

## `return`

Syntax:

```c
return;
return expr;
```

Return can appear inside any block; it returns from the current function call.
