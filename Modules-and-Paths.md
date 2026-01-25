# Modules (load/require) & Paths

CupidScript implements basic file execution helpers in the stdlib.

## Current Directory Stack

The VM tracks a directory stack. When you call `load("rel.cs")` or `require("rel.cs")`:

* If the path is absolute, it's used directly.
* If the path is relative, it's joined with the VM's current directory.

This is used so scripts can load other scripts relative to themselves.

## `load(path)`

Runs a file immediately (every time you call it).

```c
load("util.cs");
load("util.cs"); // runs again
```

## `require(path)`

Runs a file only once per resolved path.

```c
require("util.cs");
require("util.cs"); // no-op, returns true
```

Internally, it stores resolved paths in a require-list and checks future calls.

## Path Helpers

Use:

* `path_join(a,b)`
* `path_dirname(p)`
* `path_basename(p)`
* `path_ext(p)`

Example:

```c
let p = path_join("src", "main.cs");
print(path_dirname(p));
print(path_basename(p));
print(path_ext(p));
```
