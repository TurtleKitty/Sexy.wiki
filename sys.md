## sys

This object is magic.  It exists only at the top level of the program.

**sys.stdin**  **sys.stdout**  **sys.stderr**  
Standard input, output, and error ports.

**sys.read**  
Shorthand for sys.stdin.read.

**sys.write**  
Shorthand for sys.stdout.write.

**sys.print**  
Shorthand for sys.stdout.print.

**sys.say**  
Shorthand for sys.stdout.say.

**sys.carp**  
Shorthand for sys.stderr.say.

**sys.test**  
Takes a name and an expression.  
If the expression evaluates to true, it prints (name ok).  
If false, it prints (name FAIL).  

**sys.time**  **sys.ts**  
Time functions.

```scheme
(sys.time)
    -> 1439167942

sys.ts
    -> 1439167942
```

**sys.uname**  
System information.

**sys.hostname**  
System hostname.

**sys.env**  
The interface to the operating system environment.

```scheme
(sys.env.get "SHELL") ; get accepts a text
   -> "/bin/bash"

(sys.env.get 'SHELL)  ; or a symbol
   -> "/bin/bash"

(sys.env.set! 'FOO "23") ; values must be texts
   -> "23"

(sys.env.get 'FOO)
   -> "23"

(sys.env.del! 'FOO)
   -> null

(sys.env.get 'FOO)
   -> null
```

**(sys.srand n)**

Seed the pseudorandom number generator with the value **n**.

```scheme
(sys.srand 99999)
    -> null

(ndx 10 6)
    -> 31

(ndx 10 6)
    -> 41

(ndx 10 6)
    -> 34

(sys.srand 99999)
    -> null

(ndx 10 6)
    -> 31

(ndx 10 6)
    -> 41

(ndx 10 6)
    -> 34
```

**sys.fs**

This is the interface to the file system.  
**read** and **write** open the given pathname as a port.  
**from** and **to** each accept a path and a function of one variable that will be passed the opened port.  
**mv**, **cp**, **ln**, **rm**, **stat**, **pwd**, **cd**, **chroot**, **ls**, **mkdir**, **rmdir**, are gateways to their *nix equivalents.  
**tmp-dir** behaves like mktmp -d.  
**listen** creates a unix socket listener.  **connect** connects to a unix socket.  **socket-pair** returns a pair of connected sockets.  
**symlink?** returns true if the path is a symlink.  For real.

```scheme
(sys.fs.read "foo.txt")
    -> #<input port "foo.sex"\>

(sys.fs.write "foo.txt")
    -> #<output port "foo.sex">

(def tmp sys.fs.tmp)
    -> "/tmp/tempb737.13031.tmp"

(def nu-tmp "/tmp/tmp.txt")
(def fbb "/tmp/foobarbaz.txt")

(sys.fs.to
    tmp
    (fn (p)
        (p.write '(foo bar baz))
        p.flush))

    -> null

(sys.fs.from
    tmp
    (fn (p)
        p.to-text))

    -> "(foo bar baz)"

(sys.fs.stat tmp)
    -> (vector:
           74704580
           33188
           1
           1000
           1000
           13
           1439126396.0
           1439126398.0
           1439126398.0
           31
           0
           4096
           8)

(sys.fs.mv tmp nu-tmp)
    -> 13 ; runes transferred

(sys.fs.cp nu-tmp fbb)
    -> 13

(sys.fs.ln fbb "/tmp/fbb.txt")
    -> null

(sys.fs.symlink? fbb)
    -> false

(sys.fs.symlink? "/tmp/fbb.txt")
    -> true

(sys.fs.rm nu-tmp)
    -> null

(sys.fs.rm fbb)
    -> null

(sys.fs.rm "/tmp.fbb.txt")
    -> null

sys.fs.pwd
    -> "/home/turtlekitty/dev/sexy"

(def t sys.fs.tmp-dir)
    -> "/tmp/tempcbec.4412"

(sys.fs.cd t)
    -> null

(sys.fs.mkdir "foo")
    -> null

(def t-foo (cat t "foo" with: "/"))
    -> "/tmp/tempcbec.4412/foo"

(sys.fs.ls t)
    -> ("foo")

(sys.fs.ls t-foo)
    -> ()

(sys.fs.rmdir t-foo)
    -> null

(sys.fs.ls t)
    -> ()

(def tmp-sock sys.fs.tmp)
    -> "/tmp/temp2133.9373.tmp"

(def server (sys.fs.listen tmp-sock))
    -> (fs-listener "/tmp/temp2133.9373.tmp")

(def client (sys.fs.connect tmp-sock))
    -> (socket "/tmp/temp2133.9373.tmp")

(def s-sock server.accept)
    -> (socket "/tmp/temp2133.9373.tmp")

(s-sock.say "Yo.")
    -> null

client.read-line
    -> "Yo."

(def socks sys.fs.socket-pair)
    -> (pair: (socket ?) (socket ?))

(socks.head.say "Hi!")
    -> null

socks.tail.read-line
    -> "Hi!"
```

**sys.tcp**  
Your gateway to the Internet.

```scheme
(def server (sys.tcp.listen "localhost" 9000))
    -> (tcp-listener "localhost" 9000)

(def client (sys.tcp.connect "localhost" 9000))
    -> (socket "127.0.0.1" 57097 -> "127.0.0.1" 9000)

(def s-sock server.accept)
    -> (socket "127.0.0.1" 9000 -> "127.0.0.1" 57097)

(s-sock.say "Sup?")
    -> null

client.read-line
    -> "Sup?"
```

**sys.proc**

```scheme
sys.proc.pid
    -> 10600

sys.proc.uid
    -> 1000

sys.proc.gid
    -> 1000

sys.proc.parent-pid
    -> 10599

(sys.proc.process-gid sys.proc.pid)
    -> 10600

(sys.proc.run "date +%s")
    -> 10604
    -> 1439168695

(sys.proc.sleep 1)  ; Zzzzz...

(sys.proc.fork
    (thunk
        (sys.say "Beware!  I live.")
        (sys.say "Run, coward!!!")
        (sys.proc.exit)))

    -> 10605
    -> Beware!  I live.
    -> Run, coward!!!
```

**sys.signal**

Send and receive *nix signals.

```scheme
(fun buddy ()
    (fun greeter ()
        (sys.say "Hi, buddy!")
        (sys.proc.sleep 1)
        (greeter))
    (fun sulker ()
        (sys.say "Hi, buddy!")
        (sys.proc.sleep 5)
        (sulker))
    (sys.signal.handle
        sys.signal.hup
        (fn (s)
            (sys.say "HUP? Ha! I laugh at you.")
            (greeter)))
    (sys.signal.handle
        sys.signal.int
        (fn (s)
            (sys.say "Nyah nyah...")
            (greeter)))
    (sys.signal.handle
        sys.signal.quit
        (fn (s)
            (sys.say "Still here, buddy!")
            (greeter)))
    (sys.signal.handle
        sys.signal.abrt
        (fn (s)
            (sys.say "hehehe...")
            (greeter)))
    (sys.signal.handle
        sys.signal.term
        (fn (s)
            (sys.say
                (text:
Aw, man... TERM?
That is cold, buddy.
I ain't talkin to you no more.
                ))
            (sys.signal.mask sys.signal.hup)
            (sys.signal.mask sys.signal.int)
            (sys.signal.mask sys.signal.quit)
            (sys.signal.mask sys.signal.abrt)
            (sys.signal.mask sys.signal.term)
            (sulker)))
    (sys.signal.handle
        sys.signal.cont
        (fn (s)
            (sys.say "YES! I knew you loved me.")
            (sys.signal.unmask sys.signal.hup)
            (sys.signal.unmask sys.signal.int)
            (sys.signal.unmask sys.signal.quit)
            (sys.signal.unmask sys.signal.abrt)
            (sys.signal.unmask sys.signal.term)
            (greeter)))
    (sys.say "Buddy handlers online.")
    (greeter))

(sys.say "Forking Buddy...")
(def buddy-pid (sys.proc.fork buddy))
(sys.say (cat "Buddy PID: " buddy-pid))

(sys.proc.sleep 3)
(sys.say "HUP")
(sys.signal.send buddy-pid sys.signal.hup)

(sys.proc.sleep 3)
(sys.say "INT")
(sys.signal.send buddy-pid sys.signal.int)

(sys.proc.sleep 3)
(sys.say "QUIT")
(sys.signal.send buddy-pid sys.signal.quit)

(sys.proc.sleep 3)
(sys.say "ABRT")
(sys.signal.send buddy-pid sys.signal.abrt)

(sys.proc.sleep 3)
(sys.say "TERM")
(sys.signal.send buddy-pid sys.signal.term)

(sys.proc.sleep 3)
(sys.say "QUIT")
(sys.signal.send buddy-pid sys.signal.quit)

(sys.proc.sleep 3)
(sys.say "TERM")
(sys.signal.send buddy-pid sys.signal.quit)

(sys.proc.sleep 3)
(sys.say "CONT")
(sys.signal.send buddy-pid sys.signal.cont)

(sys.proc.sleep 3)
(sys.say "STOP")
(sys.signal.send buddy-pid sys.signal.stop)

(sys.proc.sleep 3)
(sys.say "CONT")
(sys.signal.send buddy-pid sys.signal.cont)

(sys.proc.sleep 5)
(sys.say "KILL")
(sys.signal.send buddy-pid sys.signal.kill)


Forking Buddy...
Buddy PID: 15855
Buddy handlers online.
Hi, buddy!
Hi, buddy!
Hi, buddy!
HUP
HUP? Ha! I laugh at you.
Hi, buddy!
Hi, buddy!
Hi, buddy!
INT
Nyah nyah...
Hi, buddy!
Hi, buddy!
Hi, buddy!
QUIT
Still here, buddy!
Hi, buddy!
Hi, buddy!
Hi, buddy!
ABRT
hehehe...
Hi, buddy!
Hi, buddy!
Hi, buddy!
TERM
Aw, man... TERM? That is cold, buddy. I ain't talkin to you no more.
Hi, buddy!
QUIT
Hi, buddy!
TERM
CONT
YES! I knew you loved me.
Aw, man... TERM? That is cold, buddy. I ain't talkin to you no more.
Hi, buddy!
STOP
CONT
YES! I knew you loved me.
Hi, buddy!
Hi, buddy!
Hi, buddy!
Hi, buddy!
Hi, buddy!
KILL
```

### Note

All operating system interfaces are contained within **sys** - if an imported module wants to open files, fork processes, or print to **stdout**, it has to be passed this capability in the call to [[load|load]] by the top-level program.  This gives Sexy some degree of object capability security; untrusted code can be run in a sandboxed environment.

```scheme

; foo.sex

#!/usr/bin/sexy run
(load "bar.sex" sys.say sys.proc)

; bar.sex

(lib (say proc)
    (fun f ()
        (fun go (n)
            (say n)
            (proc.sleep (ndx 2 6)))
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
2
2
3
Gone!
3
3
3
3
Gone!
Gone!
Gone!
Gone!
```

