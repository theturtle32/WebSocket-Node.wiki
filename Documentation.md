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


WebSocketServer Events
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
