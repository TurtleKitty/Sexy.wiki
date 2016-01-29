## del!

Destroy a name, removing it from the environment.  Said name must have been previously bound by [[def|def]].

```scheme
(def x 5)
   -> 5

x  -> 5

(del! x)
   -> null

x  -> ERROR, undefined symbol

(del! x)
   -> ERROR, undefined symbol
```
