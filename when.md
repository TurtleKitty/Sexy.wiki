## when

This operator is a one-armed version of if. It is most useful for side effects.

    (def some-variable null)

    (fun foo (x)
        (when x
            (set! some-variable true)
            (sys.say "Yay!")))

    (foo 0)  ; no output
    some-variable -> null
    (foo 1)
    -> Yay!
    some-variable -> true
