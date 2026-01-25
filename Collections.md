# Collections (list / map)

## Lists

### Create

```c
let xs = list();
let ys = [];           // empty list literal
let zs = [1, 2, 3];    // list literal with elements
```

### Push / Pop

```c
push(xs, 123);
let v = pop(xs);
```

* `push(list, value)` appends
* `pop(list)` returns last element or `nil` if empty

### Length

```c
len(xs)
```

### Indexing

```c
xs[0]
xs[i]
```

Rules:

* index must be `int`
* negative or out of range returns `nil`

### Assigning by index

```c
xs[2] = 999;
```

This can grow the list:

* Missing intermediate elements become `nil`

### Insert / Remove

```c
insert(xs, index, value)  // insert at position
remove(xs, index)         // remove and return element at index
```

### Slice

```c
let sub = slice(xs, start, length);
```

Returns a new list with elements from `start` (inclusive) for `length` elements.

## Maps

Maps use **string keys**.

### Create

```c
let m = map();
let m2 = {};                          // empty map literal
let m3 = {"name": "Frank", "age": 30}; // map literal
```

### Set / Get

```c
mset(m, "name", "Frank");
print(mget(m, "name"));
```

* Missing key returns `nil`

### Has Key

```c
mhas(m, "name") // bool
```

### Keys

```c
let ks = keys(m); // list of strings
```

### Values

```c
let vs = values(m); // list of values
```

### Items (key-value pairs)

```c
let pairs = items(m); // list of [key, value] lists
```

### Delete Key

```c
mdel(m, "key"); // removes the key
```

### Indexing with strings

```c
m["name"]
```

### Field access on maps

If `m` is a map, `m.name` reads `m["name"]`.

If `m` is *not* a map, field access is a runtime error.
