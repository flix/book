# Bugs and Unreachable Code

Flix has a special function `bug` that can be used
to indicate when an internal program invariant is
broken and execution should abort.
For example:

```flix
match o {
    case Some(x) => ...
    case None    => bug("The value of `o` cannot be empty.")
}
```

The `bug` function prints its message to standard
error and crashes the program:

```
BUG: The value of `o` cannot be empty.
```

We can also use `bug` to mark code that should be
unreachable:

```flix
match k {
    case n if n == 0 => ...
    case n if n >= 0 => ...
    case n if n <= 0 => ...
    case _           => bug("unreachable: every integer is covered.")
}
```

Use of `bug` should be avoided whenever possible.

> **Note:** Older Flix programs use `bug!` and `unreachable!`. The `bug!`
> function is an alias for `bug` and will be removed. We recommend using
> `bug` in place of both.
