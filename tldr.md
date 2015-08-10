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

A string of runes is called a [[text|text]].  They have built-in messages for dealing with regexen.  They are normally delimited by quotes ("Hi guys!\n"), but there are also reader literals for unescaped quoting (text: ...) and string interpolation (template: ...).

The humble [[pair|pair]] is the simplest compound data structure.  Lists are made from pairs, and Sexy code is made from lists.

A [[vector|vector]] is like a heterogeneous array.

A [[record|record]] is an unordered set of pairs (hashtables, under the hood).

Every Sexy [[function|function]] is first class, is variadic, and can accept arbitrary optional arguments. 

Sexy [[operators|operator]] are functions that run at compile time.  They alter source code to create new syntax.

Sexy [[environments|environment]] are first-class as well.  They can be access with the **env** operator.

A [[port|port]] is a stream of runes.  Input ports have a number of useful parsing primitives.  Output ports can write, print, or say things to the outside world.

Sexy supports both [[tcp|tcp-socket]] and [[unix|fs-socket]] sockets.

Programmers can create their own data types with the [[object|object]] function.  The **auto:** option allows the creation of thunks that auto-execute on message reception.  The **resend:** keyword allows an object to easily delegate messages to another object.  The **default:** keyword allows an object to answer arbitrary messages it does not understand.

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

## Conditionals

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

## Functions

```scheme
(def square
    (fn (x)
        (* x x)))

(fun square-2 (x)
    (* x x))

(def square-3
    (_ (* _ _)))
```

## Recursion and loops

Sexy has tail-call optimization, so a program written in tail-recursive form can loop forever without blowing the stack.  [[let|let]] is useful for anonymous recursion.  The [[while|while]] form has **next** and **last** operators.  [[for|for]] has **next**, **last**, and **redo**.

```scheme
(let loop (x items.head xs items.tail acc ())
    (if items.tail
        (send (pair x acc) 'reverse)
        (loop xs.head xs.tail (pair x acc))))

(let (i 0 total 0)
    (while (< i 20)
        (set! total (+ total i))
        (set! i i.inc)
        (list i total)))

    -> (20 190)

(for (i 0 total 0) (<= i 20) (set! i i.inc)
    (set! total (+ total i))
    total)

    -> 210
```

## Quoting

```scheme
(def foo 17)
(def bar (list 1 2 3))

foo
    -> 17

(quote foo)
    -> foo

'foo
    -> foo

bar
    -> (1 2 3)

'bar
    -> bar

(qq (foo bar))
    -> (foo bar)

(qq ((unq foo) (unq bar)))
    -> (17 (1 2 3))

`(,foo ,bar)
    -> (17 (1 2 3))

(qq ((unq foo) (unqs bar)))
    -> (17 1 2 3)

`(,foo @bar)
    -> (17 1 2 3)
```

## Features

Sexy has a number of fun features.

### Lisp-1 syntax

Sexy code is composed of [S-expressions](https://en.wikipedia.org/wiki/S-expression), except that it does not recognized dotted pairs.  Structures in parentheses are assumed to be lists unless they begin with a keyword, indicating a reader literal.  There are special [[literals|reader literals]] for quasiquotation and such as well.

```scheme
(1 2 3) -> list
(pair: x y) -> pair
(vector: 1 2 3) -> vector
(record: x 1 y 2) -> record
```

There is a single namespace for data and procedures, as in Scheme.

Lists that begin with something other than a keyword are interpreted as code.  The head of the list (the first item) should be either an operator, a function, or another object that responds to the **apply** message.

### Tail-call optimization

As mentioned, a tail-recursive Sexy program can loop forever without devouring all the RAM.

### Immutable global environment

The Sexy global environment is sacred.  Its names cannot be reassigned or shadowed.  This helps eliminate a certain class of symbol capture problems with macros.  So long as your operators are pure - that is, relying only on global operators and functions or other pure operators - you should have little to fear.  **fn** will always mean **fn**.

### Classless object machinery for easy composition and delegation

[[The Sexy object system|object]] resembles Self more than Smalltalk or Java.  There are no built-in classes, per se.  An object is a single entity, created to respond to certain messages; a "class" is nothing more than a factory function that takes some arguments and returns a particular kind of object.  The **auto:** keyword tells an object to execute the thunk named as an auto, rather than returning it.  The **resend:** keyword allows for an object to delegate messages to as many other objects as it likes, all without tears.  **default:** allows objects to answer a message it doesNotUnderstand.

### Delimited lexical scope

Like Scheme, Sexy is lexically-scoped by default.  However, the [[wall|wall]] operator allows one to delimit the extent to which subforms can capture the enclosing environment.

### First-class environments

The [[env|environment]] operator grants access to the local environment object.

### First-class delimited continuations

First class sub-continuation capture gives the programmer the ability to build coroutines, dynamic scope, backtracking, or any other fancy control structure without some of the [sorrow](http://okmij.org/ftp/continuations/against-callcc.html) of full continuation capture.

[[gate|gate]] and [[capture|capture]] correspond to **reset** and **shift** in the academic literature on delimited continuations.


* object capability security on operating system interfaces

* restartable exceptions

* dirty Common-Lisp-style macros

* lexically scoped module import via HTTP

* parameterized, recursive modules

* generic functions with predicate dispatch

* reader literals for text construction and variable interpolation

