# Higher-Kinded Types

Flix supports [higher-kinded
types](https://en.wikipedia.org/wiki/Kind_(type_theory)), hence traits can
abstract over _type constructors_.

For example, the `Functor` trait from the Standard Library captures mapping over
any collection of the shape `m[a]` where `m` is a type constructor of kind
`Type -> Type` and `a` is the element type of kind `Type`:

```flix
trait Functor[m: Type -> Type] {
    pub def map(f: a -> b \ ef, x: m[a]): m[b] \ ef
}
```

To use higher-kinded types Flix _requires_ us to provide kind annotations, i.e.
the trait has to declare `m: Type -> Type` to inform Flix that `Functor`
abstracts over type constructors.

Since `Functor` is already defined, we do not declare it ourselves. The Standard
Library implements `Functor` for `Option`:

```flix
instance Functor[Option] {
    pub def map(f: a -> b \ ef, o: Option[a]): Option[b] \ ef = Option.map(f, o)
}
```

and for `List`:

```flix
instance Functor[List] {
    pub def map(f: a -> b \ ef, l: List[a]): List[b] \ ef = List.map(f, l)
}
```

## The Flix Kinds

Flix supports the following kinds:

- `Type`: The kind of Flix types.
    - e.g. `Int32`, `String`, and `List[Int32]`.
- `RecordRow`: The kind of rows used in records
    - e.g. in `{x = Int32, y = Int32 | r}` the type variable `r` has kind `RecordRow`.
- `SchemaRow`: The kind of rows used in first-class Datalog constraints
    - e.g. in `#{P(Int32, Int32) | r}` the type variable `r` has kind `SchemaRow`.

Flix can usually infer kinds. For example, we can write:

```flix
def sum(r: {x = t, y = t | r}): t with Add[t] = r#x + r#y
```

and have the kinds of `t: Type` and `r: RecordRow` automatically inferred.

We can also explicitly specify them as follows:

```flix
def sum[t: Type, r: RecordRow](r: {x = t, y = t | r}): t with Add[t] = r#x + r#y
```

but this style is not considered idiomatic.

Flix requires explicit kind annotations in four situations:

- For type parameters of non-Type kind on enums.
- For type parameters of non-Type kind on type aliases.
- For type parameters of non-Type kind on traits.
- For type members of a non-Type kind in a trait.

The most common scenario where you will need a kind annotation is when you want
a type parameter or type member to range over an effect.

## Higher-Kinded Types vs. Associated Types

In practice higher-kinded types and associated types can be used to define
similar abstractions.

For example, as we have seen, the Standard Library defines the `ForEach` trait
with an _associated type_:

```flix
trait ForEach[t] {
    type Elm: Type
    type Aef: Eff = {}
    pub def forEach(f: ForEach.Elm[t] -> Unit \ ef, t: t): Unit \ ef + ForEach.Aef[t]
}
```

The trait could instead have been defined with a _higher-kinded type_, like
`Functor`: with a type parameter `t: Type -> Type` and a `forEach` function that
takes a collection of type `t[a]`.

In the case of `ForEach`, the definition with an associated type is more
flexible, since we can implement an instance for `String` with associated
element type `Char`. However, higher-kinded types are still useful. Notably the
kind of `m` in the `Functor` trait ensures that every `Functor` implementation
is structure preserving. That is, we know that when we `map` over e.g. an
`Option[a]` then we get back an `Option[b]`.
