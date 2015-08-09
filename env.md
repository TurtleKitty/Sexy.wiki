## env

This operator is a pointer to the current lexical [[environment|environment]].

```scheme
(let (x 1 y 2) env)
    -> (record: opt (record:) return primitive-function rest () x 1 y 2)
```
