## or

This operator tests boolean disjunction.  It short-circuits; if it finds a true value, it stops.

```scheme
(or 1 2) -> 1
(or 0 0 3) -> 3
(or 0 "" ()) -> false
```
