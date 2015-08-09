## papply

Partially applies a function to the given arguments.

```scheme
(let (x (papply list 'partially 'applied 'list))
    (x 1 2 3))

-> (partially applied list 1 2 3)
```