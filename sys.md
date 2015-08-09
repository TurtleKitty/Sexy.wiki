## sys

This object is magic.  It exists only at the top level of the program.

**stdin**
**stdout**
**stderr**
**view**
**env**
    **get**
    **set!**
    **del!**
**srand**
**file**
    **read**
    **write**
    **from**
    **to**
    **stat**
    **symlink?**
    **rm**
    **cp**
    **mv**
    **ln**
    **tmp**
**dir**
    **pwd**
    **chdir**
    **chroot**
    **mk**
    **rm**
    **tmp**
**tcp**
    **connect**
    **listen**
**signal**
    **send**
    **mask**
    **masked?**
    **unmask**
    **handler**
    **handle**

All operating system interfaces are contained within **sys** - if an imported module wants to open files or fork processes, it has to be passed this capability in the call to [[load|load]] by the top-level program.  This gives Sexy some degree of object capability security; untrusted code can be run in a sandboxed environment.

```scheme

; foo.sex

#!/usr/bin/sexy run
(load "bar.sex" sys.say sys.proc)

; bar.sex

(lib (say proc)
    (fun f ()
        (fun go (n)
            (say n)
            (proc.sleep (ndx 1 4)))
        (go 1)
        (go 2)
        (go 3)
        (say "Gone!")
        (proc.exit))
    (each n (range 1 5)
        (proc.fork f))
    'null)

; command line

home> ./sexy run foo.sex 
1
1
1
1
1
2
2
2
3
3
2
2
3
3
3
Gone!
Gone!
Gone!
Gone!
Gone!
```