## error

This operator calls the current error continuation with a single value.  It can be any sexy object.

```scheme
(error 'we-are-screwed)
(error (list 'dammit this that the-other-thing))
(error (: code 42 message "Bad Link!" ))
```
