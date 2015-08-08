## lib

This defines the function that will be called when the program is imported as a module.  
It can accept arguments and options just like any other function.  
It can return any value.  The return value will be the value of the (load ...) expression that imported the module.

    ; foo.sex

    (lib (x y)
        (list x y 5))

    ; bar.sex

    (use fooner (load "foo.sex" 2 3)) -> (2 3 5)
    (fooner.map (_ (* _ 2))) -> (4 6 10)