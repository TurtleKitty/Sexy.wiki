## rest

This operator points to all arguments sent to a function after the formals.

```scheme
(fun foo (x y z)
    (list x y z rest))

(foo 1 2 3) -> (1 2 3 ())
(foo 1 2 3 4 5 6 7) -> (1 2 3 (4 5 6 7))
```

At the top level of a program, rest holds a list of command line arguments.

```scheme
; foo.sex

(sys.say rest)

; command line

./sexy run foo.sex foo bar baz
(foo bar baz)
```