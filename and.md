## and

Tests conjunction of two booleans.  It short-circuits; if any expression evaluates to false, it stops.

```scheme
(and 1 2) -> true
(and 0 1) -> false
(and true false (launch-the-missile))  ; missile not launched
````
