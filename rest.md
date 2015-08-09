## rest

This operator points to all arguments sent to a function after the formals.

    (fun foo (x y z)
        (list x y z rest))

    (foo 1 2 3) -> (1 2 3 ())
    (foo 1 2 3 4 5 6 7) -> (1 2 3 (4 5 6 7))
