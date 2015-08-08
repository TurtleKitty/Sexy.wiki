## thunk

Syntactic sugar for (fn () ...).  It creates a function of no arguments from the expressions.

    (def x 1)

    (def incrementer
        (thunk
            (set! x x.inc)
            (sys.say x)))    ; (fn () (set! x x.inc) (sys.say x))

    (incrementer)
    2
    (incrementer)
    3
    (incrementer)
    4


