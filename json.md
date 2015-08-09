## json

This object contains two functions: **parse** and **stringify**.

```scheme
(json.parse (text: { "foo": 1, "bar": [ 2, 3 ], "baz": { "x": 1, "y": 2 }}))
    -> (record: foo 1 baz (record: x 1 y 2) bar (vector: 2 3))

(json.stringify (: foo 1 bar '(2 3) baz (: x 1 y 2)))
    -> "{\"baz\":{\"x\":1,\"y\":2},\"foo\":1,\"bar\":[2,3]}"
```