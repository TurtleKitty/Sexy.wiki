## send

This core function sends messages to objects.  
In fact, the dot operator is just syntactic sugar for send.

```scheme
foo.bar -> (send foo (quote bar))
```

**send** is most useful when calculating what message to send an object dynamically.

```scheme
(send foo (if predicate 'bar 'baz))
```
