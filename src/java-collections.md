# Java Collections

The [JVM package](./jvm-package.md) converts between Flix collections and Java
collections with its `toJava` and `fromJava` functions.

## Flix to Java

The `toJava` function converts a Flix collection to a Java collection:

```flix
use jvm::ToJava.toJava

def main(): Unit \ IO =
    let l = toJava(List#{"a", "b", "c"});     // java.util.List[String]
    let s = toJava(Set#{1, 2, 3});            // java.util.Set[Int32]
    let m = toJava(Map#{"a" => 1, "b" => 2}); // java.util.Map[String, Int32]
    println(l.get(0));
    println(s.contains(2));
    println(m.get("b"))
```

The function constructs a new Java collection and copies the elements into it.
Hence it takes at least linear time and has the `IO` effect. The result is a
normal Java collection (which can be modified).

A Flix `Set` becomes a `TreeSet` and a Flix `Map` becomes a `TreeMap`. Both are
ordered by the `Order` instance of the Flix elements or keys.

## Java to Flix

The `fromJava` function converts a Java collection to a Flix collection:

```flix
use jvm::FromJava.fromJava
import java.util.{List => JList}
import java.util.{Set => JSet}
import java.util.{Map => JMap}

def main(): Unit \ IO =
    let l: List[String] = fromJava(JList.of("a", "b", "c"));
    let s: Set[Int32] = fromJava(JSet.of(1, 2, 3));
    let m: Map[String, Int32] = fromJava(JMap.of("a", 1, "b", 2));
    println(l);
    println(s);
    println(m)
```

The program prints:

```
a :: b :: c :: Nil
Set#{1, 2, 3}
Map#{a => 1, b => 2}
```

We write the type of each result, because it selects the conversion: a
`java.util.List` can become a `List`, a `Chain`, or a `Vector`.

The function constructs a new Flix collection from the Java collection. Hence it
takes at least linear time. It has the `IO` effect, because a Java collection can
change. Note that a Flix `Set` or `Map` uses the `Order` instance of its elements
or keys. This may not be the same ordering as used by Java.

> **Note:** Both functions convert one layer. For example, `toJava` turns a
> `List[List[Int32]]` into a Java list of Flix lists.
