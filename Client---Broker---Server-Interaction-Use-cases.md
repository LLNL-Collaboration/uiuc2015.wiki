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

* if verify fails: close socket connection to client 
* if verify passes: start general communication over socket.
 

## Using Broker to help establish a trusted HTTPS connection between a client and server

## Using Broker to help establish an SSH tunnel a general TCP/IP socket server.

**server** --> **broker**: register service and request *port*

**broker**: generate port,generate magic key, create ssl cert, (future: register ssl cert with trusted ca)

**broker** --> **server**: return *port*, ssl cert path

**server**: open https server on *port* using ssl cert

**client(via ssh, or something like lorenz)** --> **broker** : request port #, magic key


**client**: open https connection to server (via web browser)

**client(https)** --> **server**: provide magic key

**server** --> **broker**: verify magic key

* if verify fails: close https connection to client 
* if verify passes: allow web traffic


### Q: Instead of magic key for the HTTPS case, can we use a public / private keys for the *client* to create an https server that will only allow the client to connect. Not a common case, but this may be possible. 

 

