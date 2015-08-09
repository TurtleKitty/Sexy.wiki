## assert

This operator tests a predicate and throws an error if it returns false. 

```scheme
(def x 1)

(assert (+ x 1))
-> true

(assert (- x 1))
-> ERROR (assertion-failed (- x 1))
```