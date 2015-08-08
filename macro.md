## macro

This operator is syntactic sugar for (def foo (operator ...))

    (macro fun (name vars body)
        (list 'def name
            (pair
                'fn
                (pair vars (pair body rest)))))

    ->

    (def fun
        (operator (name vars body)
            (list (quote def) name
                (pair (quote fn)
                    (pair vars (pair body rest))))))
