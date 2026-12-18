# Boxing and Unboxing

In Flix, a primitive type and its Java wrapper class are different types: an
`Int32` is not an `Integer`. We convert between the two by boxing and unboxing.

## Boxing

The following example shows how to box a primitive integer:

```flix
def f(x: Int32): String =
    let i = Int32.valueOf(x); // Integer
    i.toString()
```

Here the call to `Int32.valueOf(x)` returns an `Integer` object. Since `i` is an
object, we can call `toString` on it.

## Unboxing

The following example shows how to unbox two Java `Integer` objects:

```flix
import java.lang.Integer

def sum(x: Integer, y: Integer): Int32 =
    Int32.intValue(x) + Int32.intValue(y)
```

Here the call to `Int32.intValue` returns an `Int32` primitive value.

Boxing and unboxing are pure operations. Every primitive type has such a pair of
functions: `Int64.valueOf` and `Int64.longValue`, `Bool.valueOf` and
`Bool.booleanValue`, and so on.

## Passing Primitive Values to Java

When we pass a primitive value to a Java method that takes an object, Flix boxes
the value for us:

```flix
import java.util.ArrayList

def main(): Unit \ IO =
    let l: ArrayList[Int32] = new ArrayList();
    discard l.add(42);
    println(l.get(0))
```

Here `l` is a Java list of `Int32` values: Flix boxes the argument of `add` and
unboxes the result of `get`.

> **Note:** The `Box` trait of the [JVM package](./jvm-package.md) boxes and
> unboxes a value of any primitive type.
