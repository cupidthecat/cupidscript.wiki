# Errors & Debugging

CupidScript has two major error classes:

* Parse errors (lexer/parser)
* Runtime errors (VM)

## Parse Errors

When parsing fails, the parser produces an allocated error string like:

```
Parse error at <input>:line:col: message
```

Examples:

* "expected expression"
* "expected ')'"
* "expected '{'"
* "expected function name"
* "invalid assignment target"

## Runtime Errors

Runtime errors include source location:

```
Runtime error at source:line:col: message
```

Common runtime errors:

* undefined variable
* type error: arithmetic expects int
* division by zero
* mod by zero
* comparisons require both ints or both strings
* attempted to call non-function
* wrong argument count
* indexing expects list[int] or map[string]
* field access expects map

## Stack Traces

Your VM maintains a call frame stack for:

* native function calls
* user-defined function calls
* dotted "method/global fallback" calls

When an error occurs, the VM appends:

```
Stack trace:
  at func (file:line:col)
  at ...
```

This makes it practical to debug scripts without a debugger attached.

## Tips

* When building larger scripts, wrap assumptions with `assert(...)`.
* Use `typeof(x)` when debugging dynamic type issues.
* Use `fmt("%v", x)` or `print(x)` to inspect values.
