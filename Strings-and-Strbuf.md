# Strings & strbuf

## Strings

### Literals

```c
"hello"
"line1\nline2"
```

Escapes supported:

* `\n \t \r \" \\`
* Unknown escapes become literal character (e.g. `\q` → `q`)

### Concatenation with `+`

* `int + int` → arithmetic
* If either side is a string → string concatenation

  * non-string side is rendered as an integer string in the current implementation (best behavior guaranteed for ints; other objects use a generic representation in some contexts)

Example:

```c
print("x=" + 10);
```

### String helpers (stdlib)

See `Standard-Library.md` for:

* `str_find`
* `str_replace`
* `str_split`
* `substr`
* `join`
* `to_str`
* `to_int`

## strbuf (string builder)

Create:

```c
let b = strbuf();
```

Methods are invoked via "field call" syntax:

```c
b.append("hi");
b.append(123);
b.append(true);
b.append(nil);

print(b.str());
print(b.len());
b.clear();
```

### Methods

#### `append(value)`

Appends:

* string contents
* integer as decimal
* bool as `true`/`false`
* nil as `nil`

Anything else may fail (runtime error).

#### `str()`

Returns current contents as an immutable `string`.

#### `clear()`

Resets buffer to empty.

#### `len()`

Returns current length as `int`.
