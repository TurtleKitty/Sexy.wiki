## syntax-ok?

Tests the syntax of a single form for validity.

```scheme
(syntax-ok? '(if 1 2 3))
   -> true

(syntax-ok? '(if 1 2))
Syntax error:
(if 1 2)
if: too few arguments
(if <predicate> <consequent> <alternative>)

```