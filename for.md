## for

This operator is used for looping.  
The syntax is (for init-list predicate-expr update-expr body-expr body-expr ...).

    (for (i 0 total 0) (<= i 20) (set! i i.inc)
        (set! total (+ total i))
        total)

    -> 210

**next** will skip to the next iteration of the loop.

    (for (i 0 total 0) (<= i 20) (set! i i.inc)
        (when (mod i 2)
            (**next** total))
        (set! total (+ total i))
        total)

    -> 110

**redo** restarts a loop iteration without running the update expression.

    (for (i 0 total 0) (<= i 20) (set! i i.inc)
        (when (mod total 2)
            (set! total total.inc)
            (**redo** total))
        (set! total (+ total i))
        total)

    -> 220

**last** terminates a loop.

    (for (i 0 total 0) (<= i 20) (set! i i.inc)
        (when (> total 100)
            (**last** total))
        (set! total (+ total i))
        total)

    -> 105

Note: used within a **for** loop, [[return|return]] will return from the loop, rather than the enclosing function.  This is because **for** is implemented using [[let|let]], which is itself implemented using [[fn|function]].  To get the desired behavior, try (return (for ... (last ...) ...)).
