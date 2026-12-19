# Checked Type and Effect Casts

Flix supports two _safe_ upcast constructs:

- A checked *type* cast: `checked_cast(exp)`, and 
- A checked *effect* cast `checked_ecast(exp)`.

> **Note:** The `checked_cast` and `checked_ecast` expressions are guaranteed to
> be _safe_. The Flix compiler will check at compile-time that every checked
> cast cannot go wrong. 

## Checked Type Casts

The following program:

```flix
import java.lang.Object

def main(): Unit =
    let s = "Hello World";
    let _: Object = s;
    ()
```

does not compile:

```
-- Type Error [E7796] -------------------------------------------- src/Main.flix

>> Unexpected type: expected 'java.lang.Object', found 'String'.

5 |     let _: Object = s;
                        ^
                        unexpected type
```

because in Flix the `String` type is _not_ a subtype of `Object`.

We can use a checked type cast to safely upcast from `String` to `Object`:

```flix
import java.lang.Object

def main(): Unit =
    let s = "Hello World";
    let _: Object = checked_cast(s);
    ()
```

We can use the `checked_cast` construct to safely upcast any Java type to one of
its super-types:

```flix
let _: Object       = checked_cast("Hello World");
let _: CharSequence = checked_cast("Hello World");
let _: Serializable = checked_cast("Hello World");
let _: Object       = checked_cast(null);
let _: String       = checked_cast(null);
```

## Checked Effect Casts

The following program:

```flix
def f(): Int32 \ IO = 42

def main(): Unit \ IO =
    println(f())
```

does not compile:

```
-- Type Error [E6217] -------------------------------------------- src/Main.flix

1 | def f(): Int32 \ IO = 42
                     ^^
                     Unused effect: 'IO'

Explanation: To fix this, either remove 'IO' from the signature
or use the effect in the function body
```

because in Flix a top-level function cannot declare an effect that its body does
not have. Specifically, `f` is declared with the `IO` effect, but its body is
pure.

We can use a checked effect cast to safely upcast a pure expression to an
impure expression:

```flix
def f(): Int32 \ IO = checked_ecast(42)
```

The `checked_ecast` construct allows us to pretend that `42` has the `IO`
effect. This is useful when the signature of a function is fixed, for example by
a trait, but its implementation is pure.

## Function Types

Neither the `checked_cast` nor the `checked_ecast` constructs work on function types. 

For example, the following does not work:

```flix
let f: Unit -> Object = checked_cast(() -> "Hello World")
```

because it tries to cast the function type `Unit -> String` to `Unit ->
Object`.

Instead, we should write:

```flix
let f: Unit -> Object = (() -> checked_cast("Hello World"))
```

because it directly casts `String` to `Object`.