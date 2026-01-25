# Language Syntax

CupidScript uses a C-like surface syntax.

## Comments

Supported comment forms:

```c
// line comment

/* block comment */
```

Comments are skipped by the lexer alongside whitespace.

## Tokens

### Identifiers

* Start: letter or `_`
* Continue: letters, digits, `_`

### Integers

Decimal and hexadecimal integers with optional underscores:

```c
0
12345
1_000_000
0xFF
0xFF_FF_FF
```

* Decimal: `0-9` digits
* Hexadecimal: `0x` or `0X` followed by hex digits (`0-9`, `a-f`, `A-F`)
* Underscores `_` can appear anywhere in the number (ignored)

### Strings

Double-quoted strings:

```c
"hello"
"with \n escapes"
"quote: \""
"backslash: \\"
```

Escape handling (in runtime unescape):

* `\n`, `\t`, `\r`, `\"`, `\\`
* Any unknown escape `\x` becomes literal `x`

### List Literals

```c
[]
[1, 2, 3]
["a", "b", "c"]
```

### Map Literals

```c
{}
{"name": "Frank", "age": 30}
{"key": value_expr}
```

Keys must be string expressions (can be any expression that evaluates to a string).

## Operators & Punctuation

### Punctuation

`(` `)` `[` `]` `{` `}` `,` `;` `.`

### Operators

Assignment:

* `=`
* `+=`, `-=`, `*=`, `/=` (compound assignment)

Arithmetic:

* `+ - * / %`

Unary:

* `! -`

Comparison:

* `== != < <= > >=`

Boolean:

* `&& ||`

## Precedence (high to low)

1. Primary: literals, identifiers, parenthesized `(expr)`, list literals `[...]`, map literals `{...}`
2. Postfix: calls `f(...)`, indexing `a[b]`, field access `a.b`
3. Unary: `!expr`, `-expr`
4. Multiplicative: `* / %`
5. Additive: `+ -`
6. Comparison: `< <= > >=`
7. Equality: `== !=`
8. AND: `&&`
9. OR: `||`
10. Ternary: `cond ? then : else`
