## Using Broker to help establish an SSH tunnel a general TCP/IP socket server.

**client**: ssh to host

**client(via ssh)**: start **server** on host

**server** --> **broker**: register service and request *port*

**broker**: generate port, establish ssh tunneling for *port*, generate magic key

**broker** --> **server**: return *port*

**server**: open socket server on *port*

**client(via ssh)** --> **broker** : request port #, magic key

**client**: establish other end of the ssh tunnel

**client**: open socket to server

**client(via socket)** --> **server**: provide magic key

**server** --> **broker**: verify magic key

  *if verify fails: close socket connection to client 

  *if verify passes: start general communication over socket.
 





