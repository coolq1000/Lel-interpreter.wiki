I recommend that you read the `Expressions and Operators` wiki page first.

You can create functions in this variation of LEL like so,

```lisp
(function fn(x y z)
    ; Set summed to `x + y`,
    (let summed (+ x y))
    ; Return `summed + z`,
    (+ summed z)
)
```

As you may have noticed, functions always returns the last expression. So `(+ summed z)` gets returned.

To call a functions, use it like an operator,
```lisp
(test 1 2 3)
>>> 6.0
```
