Lel, as of now, has no concept of scopes, keep this in mind!

This means you can technically do this,

```lisp
(function test(x)
    ; Add x to itself and return it,
    (+ x x)
)
(test 2)
>>> 4.0
(print x)
; Actually works...
>>> 4.0
```
