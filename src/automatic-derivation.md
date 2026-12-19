# Automatic Derivation

Flix supports automatic derivation of several traits, including:

- `Eq` — to derive structural equality on the values of a type.
- `Order` — to derive a total ordering on the values of a type.
- `ToString` — to derive a human-readable string representation on the values of a type.
- `Coerce` - to convert simple data types to their underlying representation.

## Derivation of Eq and Order

We can automatically derive instances of the `Eq` and `Order` traits using
the `with` clause in the `enum` declaration. For example: 

```flix
enum Shape with Eq, Order {
    case Circle(Int32)
    case Square(Int32)
    case Rectangle(Int32, Int32)
}
```

The derived implementations are structural and rely on the order of the case
declarations:

```flix
def main(): Unit \ IO = 
    println(Shape.Circle(123) == Shape.Circle(123)); // prints `true`.
    println(Shape.Circle(123) != Shape.Square(123)); // prints `true`.
    println(Shape.Circle(123) <= Shape.Circle(123)); // prints `true`.
    println(Shape.Circle(456) <= Shape.Square(123))  // prints `true`.
```

> **Note**: Automatic derivation of `Eq` and `Order` requires that the inner
> types of the `enum` implement `Eq` and `Order` themselves.

## Derivation of ToString

We can also automatically derive `ToString` instances:

```flix
enum Shape with ToString {
    case Circle(Int32)
    case Square(Int32)
    case Rectangle(Int32, Int32)
}
```

Then we can take advantage of string interpolation and write:

```flix
def main(): Unit \ IO = 
    let c = Shape.Circle(123);
    let s = Shape.Square(123);
    let r = Shape.Rectangle(123, 456);
    println("A ${c}, ${s}, and ${r} walk into a bar.")
```

which prints:

```
A Circle(123), Square(123), and Rectangle(123, 456) walk into a bar.
```

## Derivation of Coerce

We can automatically derive implementations of the `Coerce` trait.
The `Coerce` trait converts a simple (one-case) data type
to its underlying implementation.

```flix
enum Shape with Coerce {
    case Circle(Int32)
}

def main(): Unit \ IO =
    let c = Shape.Circle(123);
    println("The radius is ${coerce(c)}")
```

We _cannot_ derive `Coerce` for an enum with more than one case.
For example, if we try:

```flix
enum Shape with Coerce {
    case Circle(Int32)
    case Square(Int32)
}
```

The Flix compiler emits a compiler error:

```
-- Derivation Error [E0519] -------------------------------------- src/Main.flix

>> Cannot derive 'Coerce' for the non-singleton enum 'Shape'.

1 | enum Shape with Coerce {
                    ^^^^^^
                    non-singleton enum

Explanation: The 'Coerce' trait can only be derived for
enums with exactly one case.
```