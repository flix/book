# Debugging

When debugging, it is often helpful to output the value of an expression or
variable.

We might try something like:

```flix
def sum(x: Int32, y: Int32): Int32 =
    let result = x + y;
    println("The sum of ${x} and ${y} is ${result}");
    result
```

Unfortunately this does not work:

```
-- Type Error [E8752] -------------------------------------------- src/Main.flix

>> Unexpected effect 'IO' in {} function.

1 | def sum(x: Int32, y: Int32): Int32 =
                                      ^
                                      function is inferred to be {}

3 |     println("The sum of ${x} and ${y} is ${result}");
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        'IO' used here

Explanation: Functions without an explicit effect annotation are
inferred to be {}, meaning they may not perform effects. Since 'IO'
is an effect, it cannot be used in this function. To fix this,
either add the explicit effect annotation in the signature {IO}
or remove the use of 'IO' inside the function.
```

The problem is that `println` has the `IO` effect. Hence, we cannot use it for
print debugging inside pure functions. We could make our `sum` function have
the `IO` effect, but that is rarely what we want. Instead, Flix has a
built-in debugging facility that allows us to do print-line debugging.

## The `Debug.dprintln` Function

Instead, we can use the `Debug.dprintln` function and write:

```flix
use Debug.dprintln;

def sum(x: Int32, y: Int32): Int32 =
    let result = x + y;
    dprintln("The sum of ${x} and ${y} is ${result}");
    result
```

Inside the `sum` function, the `dprintln` has the effect `Debug`, but due to
its special nature, the `Debug` effect "disappears" once we exit the function,
i.e. it is not part of its type and effect signature.

## Debugging with Source Locations

We can use the special _debug string interpolator_ to add source locations
to our print statements:

```flix
use Debug.dprintln;

def sum(x: Int32, y: Int32): Int32 =
    let result = x + y;
    dprintln(d"The sum of ${x} and ${y} is ${result}");
    result
```

> A longer introduction to `dprintln` is available in the
> blog post [Effect Systems vs Print Debugging: A Pragmatic Solution](https://blog.flix.dev/blog/effect-systems-vs-print-debugging/)
