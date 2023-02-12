This system call are in the same exact (approximately) order that they need to be called in.


# `getaddrinfo()`

This structure as mentioned in the [[Structs#addrinfo |addrinfo]] section will help set up the `struct`s needed later.

``` c++
int getaddrinfo(const char *node,     // e.g. "www.example.com" or IP
                const char *service,  // e.g. "http" or port number
                const struct addrinfo *hints,
                struct addrinfo **res);
```

`const char *node` is the host name you want to connect to, or an IP address

`const char *service` is the port number or the name of the specific service (found in [The IANA Port List](https://www.iana.org/assignments/port-numbers)[20](https://beej.us/guide/bgnet/html/split/footnotes.html#fn20) or the `/etc/services` file on your Unix machine) like “http” or “ftp” or “telnet” or “smtp” or whatever.

`const struct addrinfo *hints`  is a pointer to a structure you need to fill with some info


## Examples

### Server that listens on your host IP address in port 3490

``` c++
int status;
struct addrinfo hints;
struct addrinfo *servinfo;  // will point to the results

memset(&hints, 0, sizeof hints); // make sure the struct is empty
hints.ai_family = AF_UNSPEC;     // don't care IPv4 or IPv6
//hints.ai_family = AF_INET;     // Only IPv4
//hints.ai_family = AF_INET6;     // Only IPv6
hints.ai_socktype = SOCK_STREAM; // TCP stream sockets
hints.ai_flags = AI_PASSIVE;     // fill in my IP for me

if ((status = getaddrinfo(NULL, "3490", &hints, &servinfo)) != 0) {
    fprintf(stderr, "getaddrinfo error: %s\n", gai_strerror(status));
    exit(1);
}

// servinfo now points to a linked list of 1 or more struct addrinfos

// ... do everything until you don't need servinfo anymore ....

freeaddrinfo(servinfo); // free the linked-list
```

### Client that connect to "www.example.com" port 3490

``` c++
int status;
struct addrinfo hints;
struct addrinfo *servinfo;  // will point to the results

memset(&hints, 0, sizeof hints); // make sure the struct is empty
hints.ai_family = AF_UNSPEC;     // don't care IPv4 or IPv6
hints.ai_socktype = SOCK_STREAM; // TCP stream sockets

// get ready to connect
status = getaddrinfo("www.example.net", "3490", &hints, &servinfo);

// servinfo now points to a linked list of 1 or more struct addrinfos

// etc.
```


Let’s write a quick demo program to show off this information. [[System_calls_examples#`getaddrinfo()` examples:|This short program]] will print the IP addresses for whatever host you specify on the command line.

# `socket()`


``` c++
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol); 
```

The arguments to this function allow you to choose what type of socket do you want:

- `domain` 
	- `PF_INET` 
	- `PF_INET6`
- `types` 
	- `SOCKET_STREAM` 
	- `SOCKET_DGRAM`
- `protocol`
	- can be set to 00 to choose a protocol 
	-  or you can call `getprotobyname()` to look up the protocol you want
		- TCP
		- UDP


Without the `getaddrinfo()` function all this fields have to be set by hand but with it we can just call it and feed the result to socket:

``` c++
int s;
struct addrinfo hints, *res;

// do the lookup
// [pretend we already filled out the "hints" struct]
getaddrinfo("www.example.com", "http", &hints, &res);

// again, you should do error-checking on getaddrinfo(), and walk
// the "res" linked list looking for valid entries instead of just
// assuming the first one is good (like many of these examples do).
// See the section on client/server for real examples.

s = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
```

# `bind()`

Once you have a socket, you might have to associate that socket with a port on your local machine. This is commonly done if you're going to `listen()` for incoming connections.
If you are just gonna `connect()` from a client then this is unnecessary

``` c++
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, struct sockaddr *my_addr, int addrlen);
```

`sockfd` is the fd returned by `socket()`
`my_addr` is a pointer to a [[Structs#addrinfo|addrinfo]] with all the info about the address
`addrlen` is the length in bytes of the address

Here is an example that binds the socket of the host to port 3490

``` c++
struct addrinfo hints, *res;
int sockfd;

// first, load up address structs with getaddrinfo():

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // use IPv4 or IPv6, whichever
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // fill in my IP for me

getaddrinfo(NULL, "3490", &hints, &res);

// make a socket:

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// bind it to the port we passed in to getaddrinfo():

bind(sockfd, res->ai_addr, res->ai_addrlen);
```

