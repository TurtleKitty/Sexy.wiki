## fun

This op is syntactic sugar for (def name (fn ...)).

```scheme
(fun foo (x y)
    (* x y))

->

(def foo (fn (x y) (* x y)))