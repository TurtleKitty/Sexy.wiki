##

This function is shorthand for text.to-port.to-sexy.

```scheme
(parse "(def x 1) (def id (uuid)) (sys.say x id)")
    -> ((def x 1) (def id (uuid)) ((send sys (quote say)) x id))
```
