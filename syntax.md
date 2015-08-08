## syntax

This operator exports names bound to operators when called via **load**.

    ; foo.sex

    (macro m1 (x y z)
        (list 'quote (list x y z)))

    (syntax
        quote-xyz m1
        calc-xyz  m2)

    (macro m2 (x y z)
        (list 'fn (list 'v)
            (list '* 'v (+ x (* 2 y) (* 4 z)))))

    ; bar.sex

    (use foo (load "foo.sex"))
    (quote-xyz 1 2 3) -> (quote (1 2 3)) -> (1 2 3)
    ((calc-xyz 1 2 3) 4) -> ((fn (v) (* v (+ 1 (* 2 2) (* 4 3)))) 4) -> 68
