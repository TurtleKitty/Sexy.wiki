## matrix

This operator creates a vector of vectors of N dimensions.  Each list given to the form is interpreted as a vector.

```scheme
(matrix ((1 2) (3 4)) ((5 6) (7 8)))

-> (vector:
       (vector:
           (vector: 1 2)
           (vector: 3 4))
       (vector:
           (vector: 5 6)
           (vector: 7 8)))
```

**matrix** can be abbreviated **#**.

```scheme
(# ((1 2) (3 4)) ((5 6) (7 8)))

-> (vector:
       (vector:
           (vector: 1 2)
           (vector: 3 4))
       (vector:
           (vector: 5 6)
           (vector: 7 8)))
```
