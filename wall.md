## wall

This operator delimits lexical scope.  It creates a new environment, copying only the names from the current environment that it is commanded to, thus sandboxing code beneath it.

    (def x 1)
    (def y 2)
    (def z 3)
    (wall (x y) ; new environment with passed parameters
        x -> 1
        y -> 2
        z -> ERROR
