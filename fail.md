## fail

This operator calls the current error continuation with a single value.  It can be any sexy object.

```scheme
(fail 'we-are-screwed)
(fail '(dammit this that the-other-thing))
(fail (: code 42 message "Bad Link!" ))
```

See [[error|error]].