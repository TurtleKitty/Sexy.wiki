# text

A **text** object is a string of runes.  
"Hello, world!" is a text containing 13 runes.  

Text literals can be created with quotes.  Standard escapes apply:

```scheme
    \t -> $tab
    \n -> $lf
    \r -> $cr
    \\ -> $\
```

"\\\\Hello,\tworld!\r\n" creates a text with one backslash, one tab, one carriage return, and one newline.

Texts can also be created with the (text: ...) reader.  
This can be particularly useful for creating things with lots of **\**, like regular expressions.
Parentheses are allowed as long as they are properly nested.

```scheme
(text: ((\w+)\s*:\s*((\w+)&(\d+))))
    -> "((\\w+)\\s*:\\s*((\\w+)&(\\d+)))"
```

A third way to construct texts is with the (template: ...) reader.
This allows parentheses as well, and also allows the insertion of arbitrary Sexy expressions using Mustache-like syntax.

```scheme
(let (x 2 y 3)
    (template: x: {{ x }} y: {{ y }} (z: {{ (+ x y) }})
        -> "x: 2 y: 3 (z: 5)"
```

The text constructor function can take a size: option.

```scheme
(text $f $o $o size: 10) -> "foo       "
```

## predicate

**(text? x)**

```scheme
(text? "foo") -> true
(text? 'foo) -> false
(text? "x") -> true
(text? $x) -> false
(text? "") -> true
```

## messages

**x.n**, **(x n)** -> if n is a number, return the (n-1)th rune of the text.

```scheme
(def xs "foo")
x.0 -> $f
x.2 -> $o
```

**x.type** -> text

**x.clone** -> return a fresh copy of the text

**x.size** -> return the number of runes in the text

**x.to-bool** -> false if the text is empty (""), true otherwise

**x.to-symbol** -> interned version: "foo" -> foo

**x.to-keyword** -> "foo" -> foo:

**x.to-number** -> returns a number, if possible, or false, if the text is NaN.

```scheme
(send "5" 'to-number) -> 5
(send "foo" 'to-number) -> false
```

**x.to-list** -> return a list of runes in the text

```scheme
(def s "sexy\n")
s.to-list -> ($s $e $x $y $lf)
```

**x.to-stream** -> transforms the text to a stream and returns it.  Useful for parsing.

**(x.split "regex")** -> returns a list of texts split on the given text

```scheme
(def fbb "foo.bar.baz")
"foo.bar.baz"
(fbb.split "\\.")
   -> ("foo" "bar" "baz")
```

**(x.set! index value)** -> mutates the text, sets index <index> to the new value.

```scheme
(def t "1")
(t.set! 0 $2)
t -> "2"
```

**(x.take n)**, **(x.drop n)** -> returns a new string with <n> runes taken or dropped

```scheme
(def foo "sexy")
(foo.take 2) -> "se"
(foo.drop 2) -> "xy"
```

**x.trim**, **x.ltrim**, **x.rtrim** -> Remove spaces from the left, right, or both sides of a text object.

```scheme
(def fb "  foonballardy!!!  \n")
fb.ltrim -> "foonballardy!!!  \n"
fb.rtrim -> "  foonballardy!!!"
fb.trim -> "foonballardy!!!"
```

**(x.lpad $rune n)**, **(x.rpad $rune n)** -> Return a text padded to the left or right with <rune> until it is of size <n>.

```scheme
(def foo "NaN")
(foo.lpad $space 7) -> "    NaN"
(foo.rpad $0 7) -> "NaN0000"
```

**x.chomp** -> Return a text with one $lf removed from the end, if it exists.

**(x.index "subtext")** -> Return the index where the subtext begins, or false if it does not exist.

```scheme
(def s "foobarbaz")
(x.index "bar") -> 3
```

**(x.match "regex")** -> tests whether the text matchs the regular expression.  Sending the "i" flag will make it case-insensitive.

```scheme
(def s "This is one sexy language.")
(s.match "sexy") -> true
(s.match "SEXY") -> false
(s.match "SEXY" flags: "i") -> true
```

**(x.split "regex")** -> splits a text into a list of subtexts based on the given regex.

```scheme
(def s "foo_2_bar_153_baz")
(s.split (text: _\d+_)) -> ("foo" "bar" "baz")
```

**(x.capture "regex")** -> return a nested list captured subtexts.

```scheme
(def s "foo: 1, bar :99,baz:153")
(s.capture (text: (\w+).*(\d+)))
    -> (("foo" "3"))
(s.capture (text: ((\w+)\s*:\s*(\d+))+))
    -> (("foo: 1" "foo" "1") ("bar :99" "bar" "99") ("baz:153" "baz" "153"))
```

**(x.replace "regex" "replacement")** -> Return a new text with <regex> replaced.  Use the "g" flag to substitute globally.

```scheme
(def s "foo 1 foo 2 foo 3")
(s.replace "foo" "bar")
    -> "bar 1 foo 2 foo 3"
(s.replace "foo" "bar" flags: "g")
    -> "bar 1 bar 2 bar 3"
```
