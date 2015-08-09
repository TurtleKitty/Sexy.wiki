## gate

This operator delimits a user continuation.  It does not affect the error continuation used by (guard ...) and (error ...).  **gate**, along with its partner [[capture|capture]], can be used to implement any control structure: coroutines, dynamic variables, backtracking, you name it.

```scheme
(gate
    (+ 1
        (capture k (+ 1 (k (k (k 1))))))) -> 5
```
