# Standard Library

These functions are registered by `cs_register_stdlib(vm)`.

## IO / Introspection

### `print(...values)`

Prints values separated by spaces and ends with newline.

### `typeof(value) -> string`

Returns one of:
`"nil" "bool" "int" "string" "list" "map" "strbuf" "function" "native"`

### `getenv(key: string) -> string | nil`

Returns environment variable value or `nil` if missing.

### `assert(cond, message?)`

* If `cond` is falsy → runtime error
* Optional second argument string overrides error message

## Loading / Modules

### `load(path: string) -> bool`

Runs a file. Returns `true` on success, `nil`/error on failure.

### `require(path: string) -> bool`

Runs a file once per resolved path.

* Subsequent calls with the same resolved path return `true` without re-running.

## Constructors

### `list() -> list`

### `map() -> map`

### `strbuf() -> strbuf`

## Length

### `len(x) -> int`

Works for:

* string: number of bytes
* list: element count
* map: entry count
* strbuf: byte length
  Else returns 0.

## List Ops

### `push(list, value)`

### `pop(list) -> value | nil`

## Map Ops

### `mget(map, key: string) -> value | nil`

### `mset(map, key: string, value)`

### `mhas(map, key: string) -> bool`

### `keys(map) -> list[string]`

## String Ops

### `str_find(s: string, sub: string) -> int`

Returns first index or `-1`.

### `str_replace(s, old, rep) -> string`

Replaces all occurrences of `old` with `rep`.

* If `old` is empty, returns original string.

### `str_split(s, sep) -> list[string]`

Splits on a string separator.

* If `sep` is empty, returns `[s]`.

## Path Ops

### `path_join(a: string, b: string) -> string`

Joins with `/` when needed.

### `path_dirname(path: string) -> string`

Returns directory portion:

* no slash → `.`
* `/x` → `/`
* `a/b` → `a`

### `path_basename(path: string) -> string`

Returns last path component.

### `path_ext(path: string) -> string`

Returns extension without dot, or `""` if none.

## Formatting

### `fmt(format_string, ...args) -> string`

Supported specifiers:

* `%d` expects int
* `%b` expects bool
* `%s` expects string
* `%v` accepts any value (uses a generic repr)

Literal percent: `%%`

Example:

```c
print(fmt("x=%d ok=%b name=%s", 10, true, "frank"));
```

## Time

### `now_ms() -> int`

Milliseconds timestamp:

* Uses `gettimeofday` on POSIX
* Uses `clock()` fallback on Windows build

### `sleep(ms: int)`

Sleeps that many milliseconds:

* POSIX: `nanosleep`
* Windows: currently errors ("not supported in stdlib")
