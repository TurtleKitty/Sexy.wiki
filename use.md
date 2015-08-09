## use

The use operator is syntactic sugar for load.

```scheme
(use name path ...)
    -> (def name (load path ...))
```
