# Info

This will be a page to store some general concepts and some functions 

# Sockets

The main types of sockets i need to know are

- ## SOCKET_STREAM

  - Reliable 2 way connection. If u send packages 1 then 2 packages will arrive and will arrive in order.

- ## SOCKET_DGRAM

  - Doesn't need a 2 way connection and packages may be lost or out of order.



# Big and little eldian

- ## Big eldian or Network Byte Order
  - The bytes are stored the right way.
  - If you are sending something over the internet you use Big Eldian
  - ex: b34f will be stored as b3   4f

- ## Little eldian
  - The bytes are stored the oposite way.
  - ex: b34f will be stored as 4f   b3

# Conversions

|Function |Description            |
|-        |-                      |
|htons()  | host to network short |
|htonl()  | host to network long  |
|ntohs()  | network to host short |
|ntohl()  | network to host long  |
