WebSocket-Node includes both client and server functionality, available through WebSocketServer and WebSocketClient respectively.  Once a connection is established, the API for sending and receiving messages is identical whether you're acting as a client or server.

WebSocketServer
===============

`require('./path/to/WebSocketServer')`

Constructor
-----------

```javascript
new WebSocketServer([serverOptions]);
```

Methods
-------

###mount(serverOptions)

`mount` will attach the WebSocketServer instance to a Node http.Server instance. `serverOptions` is required.  If you passed `serverOptions` to the constructor, this function will automatically be invoked.

###unmount()

`unmount` will detach the WebSocketServer instance from the Node http.Server instance.  All existing connections are left alone and will not be affected, but no new WebSocket connections will be accepted.

###closeAllConnections()

Will gracefully close all open WebSocket connections.

###shutDown()

Gracefully closes all open WebSocket connections and unmounts the server from the Node http.Server instance.

Server Options
--------------
**httpServer** - (http.Server instance)  
The http server instance to attach to.  **Required**.

**maxReceivedFrameSize** - uint - *Default: 64KiB*  
The maximum allowed received frame size in bytes.  Single frame messages will also be limited to this maximum.

**maxMessageSize** - uint - *Default: 1MiB*  
The maximum allowed aggregate message size (for fragmented messages) in bytes.
            
**fragmentOutgoingMessages** - Boolean - *Default: true*  
Whether or not to fragment outgoing messages.  If true, messages will be automatically fragmented into chunks of up to `fragmentationThreshold` bytes.
            
**fragmentationThreshold** - uint - *Default: 16KiB*  
The maximum size of a frame in bytes before it is automatically fragmented.

**keepalive** - boolean - *Default: true*  
If true, the server will automatically send a ping to all clients every `keepaliveInterval` milliseconds.

**keepaliveInterval** - uint - *Default: 20000*  
The interval in milliseconds to send keepalive pings to connected clients.

**assembleFragments** - boolean - *Default: true*  
If true, fragmented messages will be automatically assembled and the full message will be emitted via a `message` event. If false, each frame will be emitted via a `frame` event and the application will be responsible for aggregating multiple fragmented frames.  Single-frame messages will emit a `message` event in addition to the `frame` event. Most users will want to leave this set to `true`.

**autoAcceptConnections** - boolean - *Default: false*  
If this is true, websocket connections will be accepted regardless of the path and protocol specified by the client. The protocol accepted will be the first that was requested by the client.  Clients from any origin will be accepted. This should only be used in the simplest of cases.  You should probably leave this set to 'false' and inspect the request object to make sure it's acceptable before accepting it.

**closeTimeout** - uint - *Default: 5000*  
The number of milliseconds to wait after sending a close frame for an acknowledgement to come back before giving up and just closing the socket.


Events
------
There are three events emitted by a WebSocketServer instance that allow you to handle incoming requests, establish connections, and detect when a connection has been closed.

###request
`function(webSocketRequest)`

If `autoAcceptConnctions` is set to `false`, a `request` event will be emitted by the server whenever a new WebSocket request is made.  You should inspect the requested protocols and the user's origin to verify the connection, and then accept or reject it by calling webSocketRequest.accept('chosen-protocol', 'accepted-origin') or webSocketRequest.reject()

###connection
`function(webSocketConnection)`

If `autoAcceptConnections` is set to `true`, a `connection` event will be emitted by the server when a new WebSocket request is made.  The server automatically accepts all connections, so the `connection` event will pass the established WebSocketConnection object.  *This should only be used in extremely simplistic test servers etc. for security reasons, as it will accept connections from any source domain.*

###close
`function(webSocketConnection)`

Whenever a connection is closed for any reason, the WebSocketServer instance will emit a `close` event, passing a reference to the WebSocketConnection instance that was closed.


WebSocketRequest
================
This object represents a client requesting to connect to the server, and allows you to accept or reject the connection based on whatever criteria you decide.

Constructor
-----------
This object is created internally by WebSocketServer.

Properties
----------
###resource

A string containing the path that was requested by the client.

###remoteAddress

The remote client's IP Address as a string.  If an X-Forwarded-For header is present, the value will be taken from that header to facilitate WebSocket servers behind a reverse-proxy.

###websocketVersion

A string containing the version of the WebSocket protocol requested by the client.

###origin

If the client is a web browser, `origin` will be a string containing the URL of the page containing the script that opened the connection.  If the client is **not** a web browser, `origin` may be `null` or "*".

###requestedExtensions

An array containing a list of extensions requested by the client.  This is not currently used for anything. **Example:**

```javascript
[
    {
        name: "simple-extension"
    },
    {
        name: "my-great-compression-extension",
        params: [
            {
                name: "compressionLevel",
                value: "10"
            }
        ]
    }
]
```

###requestedProtocols

An array containing a list of strings that indicate the subprotocols the client would like to speak.  The server should select the best one that it can support from the list and pass it to the accept() function when accepting the connection.

Methods
-------

###accept(acceptedProtocol, allowedOrigin)
*Returns: WebSocketConnection instance*

After inspecting the WebSocketRequest's properties, call this function on the request object to accept the connection.  If you don't have a particular subprotocol you wish to speak, you may pass `null` for the `acceptedProtocol` parameter.  For browser clients (in which the `origin` property would be non-null) you must pass that user's origin as the `allowedOrigin` parameter to confirm that you wish to accept connections from the given origin.  The return value contains the established `WebSocketConnection` instance that can be used to communicate with the connected client.

###reject([httpStatus], [reason])

If you decide to reject the connection, you must call `reject`.  You may optionally pass in an HTTP Status code (such as 404) and a textual description that will be sent to the client in the form of an "X-WebSocket-Reject-Reason" header.  The connection will then be closed.

Events
------

###requestAccepted
`function(webSocketConnection)`

Emitted by the WebSocketRequest object when the `accept` method has been called and the connection has been established.  `webSocketConnection` is the established `WebSocketConnection` instance that can be used to communicate with the connected client.

###requestRejected
`function()`

Emitted by the WebSocketRequest object when the `reject` method has been called and the connection has been terminated.
