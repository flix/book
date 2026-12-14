# Regions

Flix supports _scoped_ mutable memory. In Flix, all mutable memory belongs to a
_region_ that is tied to its lexical scope. When execution leaves the lexical
scope of a region, all memory in that region becomes unreachable.

Regions are useful because they enable us to implement _pure functions_ that
internally use _mutation_. We will illustrate this powerful idea with several
real-world examples, but let us first discuss how to use a region:

We introduce a new region scope with the `region` construct:

```flix
region rc { // region starts.
  ...       // the region handle `rc` is in scope.
}           // region ends and all data associated with `rc` is no longer in scope.
```

We can use regions to implement a pure `sort` function that internally uses mutation:

```flix
def sort(l: List[a]): List[a] with Order[a] =
    region rc {
        let arr = List.toArray(rc, l);
        Array.sort(arr);
        Array.toList(arr)
    }
```

Here we introduce a region named `rc`. We use the function `List.toArray` to
convert the list `l` to a mutable array `arr` associated with the region `rc`.
We then sort `arr` using `Array.sort` which uses an efficient in-place sorting
algorithm. Finally, we convert the sorted array back to a list and return it.
The `sort` function is pure, even though it internally uses mutation.

As another example, we can implement a `toString` function for `List[a]` which
is pure but internally uses a mutable `StringBuilder`:

```flix
def toString(l: List[a]): String with ToString[a] =
    region rc {
        let sb = StringBuilder.empty(rc);
        List.forEach(x -> StringBuilder.appendString("${x} :: ", sb), l);
        StringBuilder.appendString("Nil", sb);
        StringBuilder.toString(sb)
    } // scope of rc ends, the entire expression is pure.
```

The programming pattern is the same: We open a new region, allocate a
`StringBuilder` in the region, fill the builder with strings, and convert it
into one string.

We can use regions to implement certain _functional operations_ more
efficiently. For example, here is a fast implementation of `List.flatMap`:

```flix
def flatMap(f: a -> List[b] \ ef, l: List[a]): List[b] \ ef =
    region rc {
        let ml = MutList.empty(rc);
        l |> List.forEach(x -> MutList.append(f(x), ml));
        MutList.toList(ml)
    }
```

## Regions are Values

A region (or region handle) is a _value_ that can be passed as a function
argument. This is useful, for example, when we want to write a reusable function
that allocates and returns a mutable data structure.

For example, here is the `List.toMutDeque` function:

```flix
def toMutDeque(rc: Region[r], l: List[a]): MutDeque[a, r] \ { Read[r], Write[r] } =
    let d = MutDeque.empty(rc);
    foreach (x <- l) {
        MutDeque.pushBack(x, d)
    };
    d
```

The function takes a region handle `rc`, allocates a new mutable deque
(`MutDeq`) in the given region, inserts all elements of the list `l` in the
deque, and returns it.

Reading from a region `r` has the effect `Read[r]`, and writing to it, or
allocating in it, has the effect `Write[r]`. Here `toMutDeque` has both: it
allocates the deque, and `MutDeque.pushBack` reads and writes it. When the scope
of a region ends, its `Read` and `Write` effects are gone, which is why `sort`
and `toString` above are pure.

## Regions are Scoped

Regions and all memory associated with them cannot outlive their lexical scope.

Consider the following function:

```flix
def escape(): Array[Int32, r] =
    region rc {
        Array#{1, 2, 3} @ rc
    }
```

Here we allocate the `Array#{1, 2, 3}` in the region `rc` and try to return it
outside of its enclosing scope. The Flix compiler detects such escape violations
and reports an error:

```
-- Type Error [E6794] -------------------------------------------- src/Main.flix

>> Unable to unify the types: 'r' and 'rc'.

2 |     region rc {
3 |         Array#{1, 2, 3} @ rc
4 |     }

mismatched types.

Type One: Array[Int32, r]
Type Two: Array[Int32, rc]
```
