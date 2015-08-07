# object

Everything is an object in Sexy.

A programmer can go far with just the core data types, but some may wish to create their own.  For that, there is the **object** function.  

Simple objects are similar to records, but throw an error if a message is sent and not understood.

    (def obj (object 'x 1 'y 2))
    obj.x -> 1
    obj.y -> 2
    obj.z -> ERROR

Objects can contain functions.

    (fun foo (x) (+ x x))
    (fun bar (x y) (* x y))
    (def obj (object 'x 1 'y 2 'foo-thing foo 'barista bar))
    obj.x -> 1
    (obj.foo-thing 4) -> 8
    (obj.barista 2 3) -> 6

Thunks (functions of one argument) can be designated as auto-executing with the **auto:** keyword. This is useful for informational properties and side effects.

    (def val 5)
    (fun foo () (+ 10 val))
    (fun bar () (set! val val.inc))
    (def obj (object 'f foo 'b bar auto: (list foo bar)))
    obj.f -> 15
    obj.b -> 6
    val -> 6
    obj.f -> 16

Objects can be commanded to delegate certain messages to other objects with the **resend:** keyword.  Since the objects and messages to resend are explicit, and delegators have access only to the delegatees' interfaces, this gives Sexy the power of multiple "inheritance" without tears.

    (def ghost (object 'haunt ... 'wail ... 'terrify ...))
    (def robot (object 'compute ... 'fire-laser ... 'terrify ...))
    (def ghost-robot
        (object
            'name "Caspertron"
            resend: `((,ghost haunt wail) (,robot compute fire-laser terrify))))

An object can be given a default function to execute when it receives a message it doesn't understand by using the **default:** keyword.  This can imitate classical single inheritance or prototype object systems.

    (def monster
        (object
            'move ...
            'look-for-trouble...
            ... 40 other methods ...))

    (def goblin
        (object
            'name 'Goblin
            'hp 5
            default: (fn (msg) (send monster msg))))

    (def brat
        (object
            'name 'Princess
            'hp 7
            default: (fn (msg) "No!!!")))

Objects have a number of default messages, if not overridden.

**x.type** -> object

**x.view** -> object (this method can be overridden to pretty-print user-defined objects)

**x.messages** -> return a list of non-default messages the object responds to

**x.to-bool** -> true unless the object responds to no messages

**(x.responds? msg)** -> true if x responds to the message msg, false otherwise

Objects that respond to the **apply** message can be used as the head of a code list.

    (def no-way
        (object 'x 1 'y 2)) 

    (def yes-way
        (object
            'x 1
            'y 2
            'apply
                (fn (msg)
                    (send yes-way msg))))

    (yes-way 'x) -> 1
    (no-way 'x) -> ERROR

