# Common Problems

- [ToString is not defined on 't0'](#tostring-is-not-defined-on-t0)
- [Records and Complex Instances](#records-and-complex-instances)
- [Unexpected kind: expected an effect but found a type](#unexpected-kind-expected-an-effect-but-found-a-type)
- [Mismatched type arguments for effect](#mismatched-type-arguments-for-effect)

## ToString is not defined on 't0'

Given the program:

```flix
def main(): Unit \ IO =
    let l = Nil;
    println(l)
```

The Flix compiler reports:

```
-- Type Error [E7249] -------------------------------------------- src/Main.flix

>> ToString is not defined on t0. Define or derive an instance of ToString.

3 |     println(l)
        ^^^^^^^^^^
        missing ToString instance

...
```

The issue is that the empty list has the polymorphic type: `List[t0]` for any
`t0`. This means that Flix cannot select the appropriate `ToString` trait
instance.

The solution is to specify the type of the empty list. For example, we can write:

```flix
def main(): Unit \ IO =
    let l: List[Int32] = Nil;
    println(l)
```

which solves the problem because Flix can find an instance of `ToString` trait
for the concrete type `List[Int32]`.

## Records and Complex Instances

Given the program:

```flix
instance Eq[{fstName = String, lstName = String}]
```

The Flix compiler reports:

```
-- Instance Error [E1952] ---------------------------------------- src/Main.flix

>> Complex type '{ fstName = String, lstName = String }' in instance declaration for trait 'Eq'.

1 | instance Eq[{fstName = String, lstName = String}]
             ^^
             expected a type constructor applied to distinct type variables

...
```

This is because, at least for the moment, it is not possible to define
trait instances on records (or Datalog schema rows). This may change in the
future. Until then, it is necessary to wrap the record in an algebraic data
type. For example:

```flix
enum Person {
    case P({fstName = String, lstName = String})
}
```

and then we can implement `Eq` for the `Person` type:

```flix
instance Eq[Person] {
    pub def eq(x: Person, y: Person): Bool =
        let Person.P(r1) = x;
        let Person.P(r2) = y;
        r1#fstName == r2#fstName and r1#lstName == r2#lstName
}
```

## Unexpected kind: expected an effect but found a type

Given the program:

```flix
enum A[a, b, ef] {
    case A(a -> b \ ef)
}
```

The Flix compiler reports:

```
-- Kind Error [E3435] -------------------------------------------- src/Main.flix

>> Unexpected kind: expected an effect but found a type.

2 |     case A(a -> b \ ef)
                        ^^
                        expected an effect, not a type

Explanation: Types and effects are different kinds. A type like
'Int32' has kind 'Type', while an effect like 'IO' has kind 'Eff'.
A type cannot be used where an effect is expected.
```

This is because Flix assumes every un-annotated type variable to have kind
`Type`. However, in the above case `a` and `b` should have kind `Type`, but `ef`
should have kind `Eff`. We can make this explicit like so:

```flix
enum A[a: Type, b: Type, ef: Eff] {
    case A(a -> b \ ef)
}
```

## Mismatched type arguments for effect

Given the program:

```flix
eff Emit[t] {
    def emit(x: t): Unit
}

def f(): Unit \ { Emit[Int32], Emit[String] } =
    Emit.emit(42);
    Emit.emit("Hello")
```

The Flix compiler reports:

```
-- Type Error [E6795] -------------------------------------------- src/Main.flix

>> Mismatched type arguments for effect 'Emit': 'Int32' and 'String'.

5 | def f(): Unit \ { Emit[Int32], Emit[String] } =
                                   ^^^^^^^^^^^^
                                   mismatched effect type argument.

The effect 'Emit' is used with different types for its 1st type parameter 't'.

Effect One: Emit[Int32]
Effect Two: Emit[String]
```

The issue is that a [polymorphic effect](./polymorphic-effects.md) must be used
with the same type arguments throughout a function. This includes effects that
are handled inside the function.
