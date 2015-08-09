# null

**null** is the absence of value.

## predicate

**(null? x)**

````scheme
(null? null) -> true
(null? ...anything else..) -> false
````

## messages

**x.to-bool** -> false

**x.to-text** -> "null"

**x.apply** -> (throws an error)

**null** responds to every other message with itself - **null**.