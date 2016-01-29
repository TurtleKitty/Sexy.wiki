# stream

A **stream** is a window to the world outside of Sexy.
It can be a connection to a file, a pipe, a socket, or even a text.
Ports can be for input or output.
Some methods work on both port types; others make sense only for one or the other.

## predicate

**(stream? x)**

## messages

**x.type** -> stream

**x.to-bool** -> true

**x.input?** -> true if input stream, false otherwise

**x.output?** -> true if output stream, false otherwise

**x.open?** -> true if the stream is open, false if it has been closed

**x.close** -> closes the stream

## input stream messages

**x.ready?** -> returns true if there are runes waiting to be read

**x.read** -> reads a Sexy object

```scheme
(def sexprs "(foo (bar baz)) (quux 2 3)")
sexprs.to-stream.read
     -> (foo (bar baz))
```

**x.read-rune** -> reads a single rune

**x.peek-rune** -> looks at the next rune on the stream without removing it

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    p.peek-rune -> $f
    p.read-rune -> $f
    p.peek-rune -> $o
    p.peek-rune -> $o
```

**(x.assert-rune "runes")** -> reads a rune from the stream and throws an error if the rune is not found in the given text

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.assert-rune "fo") -> $f
    (p.assert-rune "fo") -> $o
    (p.assert-rune "fo") -> $o
    (p.assert-rune "fo") -> ERROR
```

**x.read-line** -> reads runes up to the next newline and returns a text

```scheme
(def lines "uno\ndos\ntres")
(let (p lines.to-stream)
    p.read-line)
        -> "uno"
```

**x.to-list** -> reads all lines until EOF and returns a list of texts

```scheme
(def lines "uno\ndos\ntres")
(let (p lines.to-stream)
    p.to-list)
        -> ("uno" "dos" "tres")
```

**x.to-text** -> reads all runes until EOF and returns a single text

**x.to-sexy** -> reads all Sexy objects and returns a list of them

```scheme
(def sexprs "(foo (bar baz)) (quux 2 3)")
sexprs.to-stream.to-sexy
    -> ((foo (bar baz)) (quux 2 3))
```

**(x.skip n)** -> discards n runes from the stream

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.skip 4)
    p.peek-rune) -> $b
```

**(x.skip-while "runes")** -> discards runes as long as the rune is found in the given text

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.skip-while "fo")
    p.peek-rune) -> $n
```

**(x.skip-until "runes")** -> discards runes until it finds one from the given text

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.skip-until "b")
    p.peek-rune) -> $b
```

**(x.read-token n)** -> reads n runes and returns a text

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.read-token 6)) -> "foonba"
```

**(x.read-token-while "runes")** -> reads runes as like as they are found in the given text and returns a text of the read runes

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.read-token-while "fon")) -> "foon"
```

**(x.read-token-until "runes")** -> reads runes until one is found from the given text and returns a text of the read runes

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (p.read-token-until "!")) -> "foonballardy"
```

**(x.read-token-if proc)** -> accepts a procedure of one parameter.  Reads runes as long as the predicate returns true for the rune.  Returns a text.

```scheme
(def fb "foonballardy!!!")
(let (p fb.to-stream)
    (def tokener (_ (and _.alpha? (!= _ $r))))
    (p.read-token-if tokener)) -> "foonballa"
```

## output stream messages

**(x.write object)** -> Calls the **view** method of the object and prints the result in a way that can be read back in by the input stream method **read**.

**(x.print object)** -> Prints the object.  Differs from **write** primarily for text objects.

**(x.say object)** -> Like print, but adds a newline to the end.

**x.nl** -> prints a newline

**x.flush** -> flushes any buffered output.

