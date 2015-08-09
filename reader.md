## reader literals

The Sexy reader recognizes several data structures.

It reads **null**, **true**, **false**, and numbers as themselves.

```scheme
null -> null
true -> true
false -> false
2 -> int
6.28 -> number
1/2 -> number
```

Single characters preceded by a dollar sign are read as [[runes|rune]].

    $f -> rune

Quoted strings of characters are read as [[texts|text]].

```scheme
"Shallow Then Halo"
```


