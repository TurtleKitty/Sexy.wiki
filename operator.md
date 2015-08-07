# operator

An **operator** is a function that runs at compile time.  
It operates on source code rather than values.  
Operators can be used to create new syntax.

New operators are created by the operator **operator**.

The **macro** operator is syntactic sugar for (def name (operator (args) ...)

    (def macro
        (operator (name vars body)
            (list 'def name
                (pair
                    'operator
                    (pair vars (pair body rest))))))
    
    (macro fun (name vars body)
        (list 'def name
            (pair
                'fn
                (pair vars (pair body rest)))))

Many core operators - such as when, cond, case, for and while - are defined in terms of others.

    (macro when (pred)
        (qq
            (if (unq pred)
                (seq (unqs rest))
                null)))

Operators, like functions...  
...close over their current lexical environment  
...have an implied (seq ...) for multiple bodies  
...are variadic and can accept optional keyword parameters


## methods

Operators share the same methods as [[functions|function]].