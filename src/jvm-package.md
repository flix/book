# The JVM Package

The [flix/jvm](https://github.com/flix/jvm) package has functions for working with
Java values: for handling `null`, for boxing and unboxing, and for converting
between Flix and Java values.

## Adding the Package

We declare the package in the `[dependencies]` section of the manifest:

```toml
[dependencies]
"github:flix/jvm" = { version = "0.4.0", mount = "jvm", security = "unrestricted" }
```

The package must be `unrestricted`, because it imports Java classes, as described
in [Trusting Dependencies](./trusting-dependencies.md). The `install` command
declares no security context, so if we add the package with `install flix/jvm`, we
set the security context by editing the manifest.

We reach the modules of the package through its mount, as described in
[Using Dependencies](./using-dependencies.md). The
[API documentation](https://flix.github.io/jvm/) lists everything in them.

## Null Values

Flix has no `null` value, but a Java method may return one. For example, the
`readLine` method of a `BufferedReader` returns `null` when there is no more
input. The `Null.toOption` function turns such a value into an `Option`:

```flix
use jvm::Null
import java.io.BufferedReader
import java.io.InputStreamReader
import java.lang.System

def main(): Unit \ IO =
    let reader = new BufferedReader(new InputStreamReader(System.in));
    match Null.toOption(reader.readLine()) {
        case Some(line) => println("Read: ${line}")
        case None       => println("No input.")
    }
```

The `Null` module has four functions:

| Function                    | Returns                                         |
|-----------------------------|-------------------------------------------------|
| `Null.isNull(x)`            | `true` if `x` is `null`.                        |
| `Null.toOption(x)`          | `Some(x)` if `x` is non-null, otherwise `None`. |
| `Null.toResult(e, x)`       | `Ok(x)` if `x` is non-null, otherwise `Err(e)`. |
| `Null.getWithDefault(d, x)` | `x` if `x` is non-null, otherwise `d`.          |

## Boxing

The `Box` trait has the functions `box` and `unbox`, and an instance for each
primitive type. We can use it to write a function that works for every primitive
type:

```flix
use jvm::Box.Box

def boxAll(l: List[a]): List[Box.Boxed[a]] with Box[a] =
    List.map(Box.box, l)
```

Here `Box.Boxed[a]` is the Java class of the boxed values: `Integer` for `Int32`,
`Long` for `Int64`, and so on. When the type is known, we need no package, as
described in [Boxing and Unboxing](./boxing-and-unboxing.md).

## Converting Values

The `toJava` function converts a Flix value to a Java value, and the `fromJava`
function converts a Java value to a Flix value:

```flix
use jvm::ToJava.toJava
use jvm::FromJava.fromJava

def main(): Unit \ IO =
    let o = toJava(Some("Hello"));       // Optional[String]
    let r: Option[String] = fromJava(o);
    println(r)
```

We write the type of `r`, because the type of the result selects the conversion.

The two functions convert between the following types:

| Flix Type                          | Java Type                          |
|------------------------------------|------------------------------------|
| `Bool`                             | `Boolean`                          |
| `Char`                             | `Character`                        |
| `Float32`, `Float64`               | `Float`, `Double`                  |
| `Int8`, `Int16`, `Int32`, `Int64`  | `Byte`, `Short`, `Integer`, `Long` |
| `BigInt`                           | `BigInteger`                       |
| `BigDecimal`                       | `BigDecimal`                       |
| `String`                           | `String`                           |
| `Option[a]`                        | `java.util.Optional[a]`            |
| `List[a]`, `Chain[a]`, `Vector[a]` | `java.util.List[a]`                |
| `Nel[a]`, `Nec[a]`                 | `java.util.List[a]`, to Java only  |
| `Set[a]`                           | `java.util.Set[a]`                 |
| `Map[k, v]`                        | `java.util.Map[k, v]`              |

[Java Collections](./java-collections.md) describes the conversion of lists, sets,
and maps.
