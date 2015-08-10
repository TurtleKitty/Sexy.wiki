# TL;DR

## Hello, world!

```scheme
(sys.say "Hello, I'm Johnny Cash.")
```

## Data types

[[null|null]] lacks value.  It's not equal to anything but itself.  It answers almost every message with **null**.

[[true|bool]] and [[false|bool]] are the boolean values.  null, 0, "", and empty lists, vectors, records, and objects evaluate to false in a boolean context.  All other values evaluate to true.

Sexy, like most programming languages, has [[numbers|number]].

Single characters are called [[runes|rune]] in Sexy and are preceded by a dollar sign: $A, $x, $λ, $א, $象.  There are special rune literals for whitespace: $space, $tab, $lf, and $cr.

A [[symbol|symbol]] names a value.  They make the best record keys and object messages.

A string of runes is called a [[text|text]].  They have built-in messages for dealing with regexen.

[pair|pair]] [[vector|vector]] [[record|record]] [[fn|function]] [[operator|operator]] [[env|environment]] [[port|port]] [[socket|socket]] [[object|object]]

## Binding and assignment

```scheme
(def foo 1)
(sys.say foo) -> 1
(set! foo 2)
(sys.say foo) -> 2
```

## Sequencing

Execute the given expressions in sequence, returning the value of the last one.  Functions and **let**s have an implied seq, so this form is mostly useful in conditionals.

```scheme
(seq
    (sys.say "Here it comes!")
    (sys.say 42)
    true)
```

## conditionals

```scheme

(if true 1 2) -> 1
(if false 1 2) -> 2

(when (= x 0)
    (sys.say "Zero!"))

(cond
    (= x 0) 'zero
    (= x 1) 'one
    default:
        (seq
            (sys.say "Fell through!")
            'infinity))

(case x
    (0) 'zero
    (1 2 3 5 7) 'small-prime-number
    (4 6 8 9) 'small-composite-number
    default: 'way-too-big)

```


Sexy has a number of fun features:

* Lisp-1 syntax
* tail-call optimization
* immutable global environment
* classless object machinery for easy composition and delegation
* delimited lexical scope
* first-class environments
* first-class delimited continuations
* object capability security on operating system interfaces
* restartable exceptions
* dirty Common-Lisp-style macros
* lexically scoped module import via HTTP
* parameterized, recursive modules
* generic functions with predicate dispatch
* reader literals for text construction and variable interpolation

