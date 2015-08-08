## or?

This operator tests boolean disjunction.  It evaluates all arguments and can be passed to other functions.

    (or 1 2) -> 1
    (or 0 0 3) -> 3
    (or 0 "" ()) -> false

