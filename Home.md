# CupidScript Wiki

CupidScript is a small embeddable scripting language with:

* A C lexer + recursive-descent parser
* A tree-walking VM (interpreter)
* Closures (function literals capture their environment)
* Basic built-in types: `nil`, `bool`, `int`, `string`, `list`, `map`, `strbuf`
* A practical standard library for scripts (printing, strings, collections, paths, time)

## Quick Example

```c
// example.cs
fn add(a, b) { return a + b; }

let xs = list();
push(xs, 10);
push(xs, 32);

print("sum:", add(xs[0], xs[1]));
```

## Language at a Glance

### Keywords

`let`, `fn`, `if`, `else`, `while`, `return`, `true`, `false`, `nil`

### Expressions

* Literals: `123`, `"hello"`, `true`, `false`, `nil`
* Arithmetic: `+ - * / %`
* Comparisons: `< <= > >= == !=`
* Boolean: `&& || !`
* Calls: `f(a, b)`
* Indexing: `xs[0]`, `m["key"]`
* Field access: `obj.field` (maps) + dotted global fallback
* Function literals: `fn(a, b) { ... }`

### Statements

* `let name = expr;`
* `name = expr;` (assign)
* `xs[i] = expr;` (setindex)
* `if (cond) { ... } else { ... }`
* `while (cond) { ... }`
* `return expr;`
* `expr;` (expression statement)

## Wiki Pages

* **Getting Started** → `Getting-Started.md`
* **Language Syntax** → `Language-Syntax.md`
* **Types & Values** → `Types-and-Values.md`
* **Control Flow** → `Control-Flow.md`
* **Functions & Closures** → `Functions-and-Closures.md`
* **Collections (list/map)** → `Collections.md`
* **Strings & strbuf** → `Strings-and-Strbuf.md`
* **Standard Library** → `Standard-Library.md`
* **Modules (load/require) & Paths** → `Modules-and-Paths.md`
* **Errors & Stack Traces** → `Errors-and-Debugging.md`
* **Implementation Notes (Lexer/Parser/VM)** → `Implementation-Notes.md`