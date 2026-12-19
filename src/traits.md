# Traits

Traits, also known as [type classes](https://en.wikipedia.org/wiki/Type_class),
support abstraction and modularity. The Flix trait system is similar to that of
Haskell and Rust, but not identical. Traits in Flix support associated types,
associated effects, and higher-kinded types. 

We illustrate traits with an example.

We can define equality on `Option[Int32]` as follows:

```flix
def equals(x: Option[Int32], y: Option[Int32]): Bool = 
    match (x, y) {
        case (None, None)         => true
        case (Some(v1), Some(v2)) => v1 == v2
        case _                    => false
    }
```

We can also define equality on `List[Int32]` as follows:

```flix
def equals(x: List[Int32], y: List[Int32]): Bool = 
    match (x, y) {
        case (Nil, Nil)           => true
        case (v1 :: xs, v2 :: ys) => v1 == v2 and equals(xs, ys)
        case _                    => false
    }
```

But what if we wanted a common abstraction for data types which support
equality? 

Here we can use traits. We can define an `Equatable` trait:

```flix
trait Equatable[t] {
    pub def equals(x: t, y: t): Bool
}
```

which has a single `equals` _trait signature_. The trait is polymorphic over the
type parameter `t` which means that we can implement `Equatable` for both
`Option[t]` and `List[t]`: 

```flix
instance Equatable[Option[t]] with Equatable[t] {
    pub def equals(x: Option[t], y: Option[t]): Bool = 
        match (x, y) {
            case (None, None)         => true
            case (Some(v1), Some(v2)) => Equatable.equals(v1, v2)
            case _                    => false
        }
}
```

Notice that we did not implement `Equatable` for `Option[Int32]`, but instead
for _any_ `Option[t]` as long as `t` itself is equatable. Moreover, instead of
comparing `v1` and `v2` directly using `==`, we call `Equatable.equals` on them. 

We can also implement `Equatable` for `List[t]`:

```flix
instance Equatable[List[t]] with Equatable[t] {
    pub def equals(x: List[t], y: List[t]): Bool = 
        use Equatable.equals;
        match (x, y) {
            case (Nil, Nil)           => true
            case (v1 :: xs, v2 :: ys) => equals(v1, v2) and equals(xs, ys)
            case _                    => false
        }
}
```

Assuming we also implement `Equatable` for `Int32`, we can use `Equatable` to
compute whether two `Option[Int32]` values are equal. But we can also compute if
two `Option[List[Int32]]` values are equal! This demonstrates the power of
abstraction: We have implemented instances for `Option[t]` and `List[t]` and we
can now reuse these instances everywhere. 

We can use our newly defined `Equatable` trait to write polymorphic functions.

For example, we can define a function to compute if an element occurs in a list:

```flix
def memberOf(x: t, l: List[t]): Bool with Equatable[t] = 
    match l {
        case Nil     => false
        case y :: ys => Equatable.equals(x, y) or memberOf(x, ys)
    }
```

We can use `memberOf` for a list of any type, as the element type implements
`Equatable`.

> **Note:** In the Flix Standard Library the `Equatable` trait is called `Eq`.
> Moreover, the `==` operator is syntactic sugar for the trait signature
> `Eq.eq`.

## Sealed Traits

We can declare a trait as `sealed` to restrict who can implement the trait.

For example:

```flix
mod Zoo {
    pub sealed trait Animal[a] {
        pub def isMammal(x: a): Bool
    }

    instance Animal[Giraffe] {
        pub def isMammal(_: Giraffe): Bool = true
    }

    instance Animal[Penguin] {
        pub def isMammal(_: Penguin): Bool = false
    }

    pub enum Giraffe
    pub enum Penguin
}
```

Here we can implement instances for `Giraffe` and `Penguin` because they occur
in the same module as the `Animal` trait. But we cannot implement `Animal` from
outside the `Zoo` module. If we try: 

```flix
mod Lake {
    pub enum Swan

    instance Zoo.Animal[Swan] {
        pub def isMammal(_: Swan): Bool = false
    }
}
```

then Flix reports:

```
-- Resolution Error [E1467] -------------------------------------- src/Main.flix

>> Trait 'Zoo.Animal' is sealed from the module 'Lake'.

21 |     instance Zoo.Animal[Swan] {
                  ^^^^^^^^^^
                  sealed trait

Explanation: A sealed trait can only be implemented within its declaring module.

  mod M {
      pub sealed trait T[a]
      instance T[Int32]       // OK: same module
  }
  mod N {
      use M.T
      instance T[String]      // not OK: different module
  }
```

> **Note:** A sealed trait must be declared inside a module. A trait at the top
> level of a file cannot be sealed.


## Malformed Traits

A trait is _not_ a C\# or Java-style interface. Specifically:

- every trait must have exactly one type parameter, and
- every signature must mention that type parameter.

For example, the following trait is incorrect:

```flix
trait Animal[a] {
    pub def isMammal(x: a): Bool      // OK     -- mentions a.
    pub def numberOfGiraffes(): Int32 // NOT OK -- does not mention a.
}
```

If we compile the above trait, Flix reports:

```
-- Resolution Error [E9736] -------------------------------------- src/Main.flix

>> Unexpected signature 'numberOfGiraffes' which does not mention the type variable 'a'.

3 |     pub def numberOfGiraffes(): Int32 // NOT OK -- does not mention a.
                ^^^^^^^^^^^^^^^^
                unexpected signature

Explanation: Every signature in a trait must mention the type variable of the trait.

  trait T[a] {
      pub def f(x: a): a    // OK
      pub def g(): Int32    // not OK
  }
```

The problem is that the signature for `numberOfGiraffes` does not mention the
type parameter `a`. 

## Complex Instances

A trait _instance_ must be defined on:

- exactly one type constructor —
- that is applied to zero or more distinct type variables. 

For example, given the `Equatable` trait from before:

```flix
trait Equatable[t] {
    pub def equals(x: t, y: t): Bool
}
```

We can implement instances for e.g.:

- `Option[a]`
- `List[a]`
- `(a, b)`

but we _cannot_ implement instances for e.g.:

- `Option[Int32]`
- `List[String]`
- `(a, Bool)` 
- `Map[Int32, v]`

If we try to implement an instance for e.g. `List[Int32]` Flix reports:

```
-- Instance Error [E1952] ---------------------------------------- src/Main.flix

>> Complex type 'List[Int32]' in instance declaration for trait 'Equatable'.

5 | instance Equatable[List[Int32]] {
             ^^^^^^^^^
             expected a type constructor applied to distinct type variables

...
```

## Overlapping Instances

We cannot implement two instances of the same trait for overlapping types.

For example, if we try to implement two instances of `Equatable` for `List[t]`:

```flix
instance Equatable[List[t]] {
    pub def equals(x: List[t], y: List[t]): Bool = ???
}

instance Equatable[List[t]] {
    pub def equals(x: List[t], y: List[t]): Bool = ???
}
```

then Flix reports:

```
-- Instance Error [E3178] ---------------------------------------- src/Main.flix

>> Overlapping instances of 'Equatable' for type 'List'.

1 | instance Equatable[List[t]] {
             ^^^^^^^^^
             first instance

5 | instance Equatable[List[t]] {
             ^^^^^^^^^
             second instance

...
```
