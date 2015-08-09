## compose

Compose functions together.

```scheme
(fun f (xs) (xs.map (_ (* _ _))))
(fun g (xs) (xs.map (_ (+ _ 10))))

((compose f g range) 1 7)
    -> (121 144 169 196 225 256 289)

((compose g f range) 1 7)
    ->(11 14 19 26 35 46 59)
```