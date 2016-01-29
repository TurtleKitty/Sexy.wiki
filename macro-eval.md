## macro-eval

This allows the programmer to define variables and procedures for use by macros during compile time.  The things so defined will disappear before runtime.

```scheme

(def foo 1)
(proc bar (x) (+ x 10))

(macro baz ()
    (... foo or bar ...)) -> ERROR

(macro-eval
    (def foo 1)
    (proc bar (x) (+ x 10)))

(macro baz ()
    (... foo or bar ...)) -> Ok!
```
