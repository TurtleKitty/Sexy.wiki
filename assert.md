## assert

This operator tests a predicate and throws an error if it returns false. 

    (def x 1)

    (assert (+ x y))
    -> true

    (assert (+ x y))
    -> ERROR (assertion-failed (+ x y)))
