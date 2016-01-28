## sys.net  

Your gateway to the Internet.  
**sys.net.tcp** has methods **listen** and **connect** for dealing with TCP sockets.  
**sys.net.http** has only one method at the moment: **get**.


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

(sys.net.http.get "http://jsonip.com/")
    -> "{\"ip\":\"70.114.225.120\",\"about\":\"/about\",\"Pro!\":\"http://getjsonip.com\"}"

```
