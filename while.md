## while

This operator is used for looping.  **while** loops until the given predicate expression returns false.  The last value of the while's body expressions becomes the return value of the **while** loop when the predicate returns false.

    (let (i 0 total 0)
        (while (< i 20)
            (set! total (+ total i))
            (set! i i.inc)
            (list i total))

    -> (20 190)

**next** can be used to skip to the next iteration of the loop.  If the predicate expression returns false at this point, the value sent to **next** is returned as the value of the while form.

    (let (i 0 total 0)
        (while (< i 20)
            (set! i i.inc)
            (when (mod i 3)
                (**next** (list i total)))
            (set! total (+ total i)) 
            (list i total)))

    -> (20 63)

**last** can be used to terminate a loop.  The value sent to **last** is returned as the value of the while form.

    (let (i 0 total 0)
        (while (< i 20) 
            (set! i i.inc)
            (when (> total 30) 
                (**last** (list i total)))
            (set! total (+ total i)) 
            (list i total)))

    -> (9 36)

Note: used within a **while** loop, [[return|function]] will return from the loop, rather than the enclosing function.  This is because **while** is implemented using [[let|let]], which is itself implemented using [[fn|function]].  To get the desired behavior, try (return (while ... (last ...) ...)).

