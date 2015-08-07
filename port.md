# port

A **port** is a window to the world outside of Sexy.  
It can be a connection to a file, a pipe, a socket, or even a text.
Ports can be for input or output.  
Some methods work on both port types; others make sense only for one or the other.

## methods

**x.type** -> port

**x.to-bool** -> true

**x.input?** -> true if input port, false otherwise

**x.output?** -> true if output port, false otherwise

**x.open?** -> true if the port is open, false if it has been closed

**x.close** -> closes the port

## input port methods

ready?
read
read-rune
peek-rune
read-line
assert-rune
skip
skip-while
skip-until
read-token
read-token-while
read-token-until
read-token-if
to-list
to-text
to-sexy

## output port methods

**(x.write object)** -> Calls the **view** method of the object and prints the result in a way that can be read back in by the input port method **read**.

**(x.print object)** -> Prints the object.  Differs from **write** primarily for text objects.

**(x.say object)** -> Like print, but adds a newline to the end.

**x.nl** -> prints a newline

**x.flush** -> flushes any buffered output.


