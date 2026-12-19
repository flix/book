# Redundancy

The Flix compiler aggressively rejects programs that contain unused elements.
The idea is to help programmers avoid subtle bugs[^1]. While this can take some
time getting used to, we believe the trade-off is worth it.

Specifically, the Flix compiler will ensure that a program does not have:

- [Unused local variables](#unused-local-variables): local variables that are declared, but never used.
- [Shadowed local variables](#shadowed-local-variables): local variables that shadow other local variables.
- [Useless expressions](#useless-expressions): pure expressions whose values are discarded.

## Unused Local Variables

Flix rejects programs with unused variables.

For example, the following program is rejected:

```flix
def main(): Unit \ IO =
    let x = 123;
    let y = 456;
    println("The sum is ${x + x}")
```

with the message:

```
-- Redundancy Error [E8736] -------------------------------------- src/Main.flix

>> Unused local variable 'y'. The variable is not referenced within its scope.

3 |     let y = 456;
            ^
            unused local variable.

Explanation: Flix does not allow unused local variables.
An unused local variable can be prefixed with an underscore to suppress
this error. For example:

    let _y = <exp>
```

Unused local variables can be prefixed by an underscore `_` to suppress the error.
For example, if we replace `y` by `_y` the above program compiles:

```flix
def main(): Unit \ IO =
    let x = 123;
    let _y = 456; // OK
    println("The sum is ${x + x}")
```

## Shadowed Local Variables

Flix rejects programs with shadowed variables.

For example, the following program is rejected:

```flix
def main(): Unit \ IO =
    let x = 123;
    let x = 456;
    println("The value of x is ${x}.")
```

with the message:

```
-- Redundancy Error [E7736] -------------------------------------- src/Main.flix

>> Shadowed name 'x'.

2 |     let x = 123;
            ^
            shadowed name.

The shadowing name was declared here:

3 |     let x = 456;
            ^
            shadowing name.

...
```



## Useless Expressions

Flix rejects programs with _pure_ expressions whose results are discarded.

For example, the following program is rejected:

```flix
def main(): Unit \ IO =
    List.forEach(_ -> (), List#{1, 2, 3});
    println("Hello World!")
```

with the message:

```
-- Redundancy Error [E8956] -------------------------------------- src/Main.flix

>> Useless expression: It is pure and its result is discarded.

2 |     List.forEach(_ -> (), List#{1, 2, 3});
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        useless expression.

Explanation: A useless expression is pure and its result is not used.
Either use the result or remove the expression.
```

An expression that has no side-effect and whose result is unused is suspicious,
since it could just be removed from the program without changing its meaning.

[^1] See e.g. [Using Redundancies to Find Errors](https://dl.acm.org/doi/abs/10.1145/605466.605475).
