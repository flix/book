# Associated Effects

We have seen how associated types increase the flexibility of traits by allowing
each instance to specify concrete types for the associated types. Associated
_effects_ work in the same manner, but concern effects. 

We motivate the need for associated effects with a simple example.

We can define a trait for types that can be divided:

```flix
trait Dividable[t] {
    pub def div(x: t, y: t): t
}
```

and we can implement the trait for e.g. `Float32` and `Int32`:

```flix
instance Dividable[Float32] {
    pub def div(x: Float32, y: Float32): Float32 = x / y
}

instance Dividable[Int32] {
    pub def div(x: Int32, y: Int32): Int32 = x / y
}
```

But what about division-by-zero? Assume we want to raise an exception and have
it tracked by the type and effect system. We would like to write:

```flix
pub eff DivByZero {
    def raise(): Void
}

instance Dividable[Int32] {
    pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
        if (y == 0) DivByZero.raise() else x / y
}
```

But unfortunately this does not quite work:

```
-- Instance Error [E2518] ---------------------------------------- src/Main.flix

>> Mismatched signature 'div' in instance declaration for trait 'Dividable'.

14 |     pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
                 ^^^
                 signature mismatch

Expected: Int32 -> (Int32 -> Int32) with Dividable[Int32]
Actual:   Int32 -> (Int32 -> Int32 \ DivByZero) with Dividable[Int32]

Explanation: The implementation must match the signature declared in the trait.
```

The problem, as the compiler explains, is that the definition of `div` in the
trait `Dividable` is declared as pure. Hence we are not allowed to raise an
exception. We could change the signature of `Dividable.div`, but that would be
problematic for the `Float32` instance, because division-by-zero returns `NaN`
and does not raise an exception. 

The solution is to use an associated effect: then the instance for `Int32` can
specify that a `DivByZero` exception may be raised whereas the instance for
`Float32` can be pure. We add an associated effect `Aef` to `Dividable`: 

```flix
trait Dividable[t] {
    type Aef: Eff
    pub def div(x: t, y: t): t \ Dividable.Aef[t]
}
```

and we re-implement the instances for `Float32` and `Int32`:

```flix
instance Dividable[Float32] {
    type Aef = {} // No exception, div-by-zero yields NaN.
    pub def div(x: Float32, y: Float32): Float32 = x / y
}

instance Dividable[Int32] {
    type Aef = { DivByZero }
    pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
        if (y == 0) DivByZero.raise() else x / y
}
```

## Associated Effects and Regions

We often want to use associated effects in combination with regions.

Recall the `ForEach` trait from the Standard Library:

```flix
trait ForEach[t] {
    type Elm: Type
    type Aef: Eff = {}
    pub def forEach(f: ForEach.Elm[t] -> Unit \ ef, t: t): Unit \ ef + ForEach.Aef[t]
}
```

The trait has instances for immutable collections, such as `List[a]` and
`Map[k, v]`, but also for mutable collections, such as `MutList[a, r]` and
`MutSet[a, r]`. Iterating through a mutable collection reads from the heap: for
example, `MutList.forEach` has the effect `Read[r]`. If the signature of
`forEach` only permitted the effect `ef` of the function `f`, there could be no
instance for `MutList[a, r]`. This is why the trait has the associated effect
`Aef`: each instance specifies the effect of iterating through its collection.

We must specify that `Aef` is an effect with the kind annotation `Aef: Eff`. If
we don't specify the kind then it defaults to `Type` which is not what we want
here. The trait also gives `Aef` the default `{}`, so an instance that does not
define `Aef` is pure.

The instance for `List[a]` uses the default:

```flix
instance ForEach[List[a]] {
    type Elm = a
    pub def forEach(f: a -> Unit \ ef, t: List[a]): Unit \ ef = List.forEach(f, t)
}
```

whereas the instance for `MutList[a, r]` defines `Aef`:

```flix
instance ForEach[MutList[a, r]] {
    type Elm = a
    type Aef = Read[r]
    pub def forEach(f: a -> Unit \ ef, l: MutList[a, r]): Unit \ ef + Read[r] =
        MutList.forEach(f, l)
}
```

Notice how the instance for `List[a]` is pure, whereas the instance for
`MutList[a, r]` specifies that there is a heap effect in region `r`.
