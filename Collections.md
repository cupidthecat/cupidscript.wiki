# Collections (list / map)

## Lists

### Create

```c
let xs = list();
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

## Maps

Maps use **string keys**.

### Create

```c
let m = map();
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

### Indexing with strings

```c
m["name"]
```

### Field access on maps

If `m` is a map, `m.name` reads `m["name"]`.

If `m` is *not* a map, field access is a runtime error.
