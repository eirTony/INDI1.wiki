# INDI1 Wiki

## API

We will create a TCP socket interface for SDK1 console functionality.

KISS (Keep It Simple Stupid) starts with SIS (Start It Simple). 
Start with session-less simple encoded atomic units of work.

### Transport 

 - Server listens on a IP port for a TCP connection.

 - Client connects to a TCP port via a pre-shared URL.

### Messaging

 - Client will initiate processing requests.

 - Server will reply with positive or negative acknowledgement.

 - Server will supply results when they are available.

#### Message

 - Message will have known binary header and footer

 - Payload will be a DOM or ??? parseable XML element including BASE64 binary data

#### Encoding

 - To Start, QTextStream