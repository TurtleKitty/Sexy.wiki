# fn

Functions are used to calculate.
New functions are created by the operator **fn**.

```scheme
(def square (fn (x) (* x x)))
(square 3) -> 9
```

The **fun** operator is syntactic sugar for (def name (fn (args) ...)

```scheme
(fun square (x) (* x x)) 
(square 5) -> 25
```

The **_** operator can be used as a short way of generating one-argument functions.

```scheme
(def nums (list 1 2 3)) 
(nums.map (_ (* _ _))) -> (1 4 9)
(nums.map (_ _.to-text) -> ("1" "2" "3")
```

Functions close over their current lexical environment.

Functions have an implied (seq ...) for multiple bodies.

```scheme
(fun foo (x) 
    (sys.print x)
    (+ x 23))
```

All functions are variadic ([[rest|rest]]) and can accept optional keyword parameters ([[opt|opt]]).

```scheme
(fun snazzer (x y)
    (if opt.snazz
        (list x y opt.snazz opt.snarf rest)
        (list x y rest)))

(snazzer 1 2) -> (1 2 ()) 
(snazzer 1 2 3) -> (1 2 (3))
(snazzer 1 2 3 4 5) -> (1 2 (3 4 5)) 
(snazzer 1 2 3 4 5 snazz: true)
    -> (1 2 true null (3 4 5)) 
(snazzer 1 2 3 4 5 snazz: true snarf: "SNARF!")
    -> (1 2 true "SNARF!" (3 4 5))
```

Sexy has tail call optimization; tail-recursive functions can recurse forever without blowing the stack.

```scheme
(fun factorial (n)
    (fun fact (n acc)
        (if (= n 1)
            acc
            (fact (- n 1) (* n acc))))
    (fact n 1))

(factorial 20000)
    -> 18192063202303451348276417568664587660... (77300 more digits)
```

A function can abort its computation early with the [[return|return]] keyword.

```scheme
(fun foo (x)
    (when (< x 10)
        return 'no-worries)
    ... some long and painful computation ...)
```

## predicate

**(fn? x)**

```scheme
(fn? +) -> true
(fn? 1) -> false
```

## messages

**x.type** ->  fn

**x.to-bool** -> true

**x.arity** -> number of formal arguments

**x.formals** -> a list of formal parameters

**x.code** -> textual description of the function

**x.env** -> the closure's lexical environment

