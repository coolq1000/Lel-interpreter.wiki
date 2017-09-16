In most Lisp-like languages, operators are actually functions.

For example to add two numbers you'd use the `+` function.
```lisp
; Addition,
(+ 1 1)
>>> 2.0

; Division,
(/ 2 2)
>>> 1.0

; Subtraction,
(- 2 1)
>>> 1.0

; Multiplication,
(* 10 10)
>>> 100.0

; Boolean operators,

; Equal to,
(= 1 1)
>>> 1.0
(= 1 0)
>>> 0.0

; Not equal to,
(! 1 1)
>>> 0.0
(! 1 0)
>>> 1.0
```

To do more advanced expressions, you can put expressions inside expressions,
```lisp
(+ 1 (* 2 2))
>>> 5.0
```
