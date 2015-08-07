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

Many core operators - such as when, cond, case, let, for, and while - are defined in terms of more primitive ones.

    (macro when (pred)
        (qq
            (if (unq pred)
                (seq (unqs rest))
                null)))

Operators, like functions...  
...close over their current lexical environment  
...have an implied (seq ...) for multiple bodies  
...are variadic and can accept optional keyword parameters


## messages

Operators are just functions that run at compile time, so they respond to the same messages as [[functions|function]].  They can be used at runtime via the magic of **apply**, but their arguments must be quoted, and their output will be unevaluated unless piped into env.eval.