# The handshake

A WebSocket connection begins life as an ordinary HTTP GET request that asks to be upgraded, and if the server agrees, that same TCP connection is switched over to the WebSocket protocol. This is why WebSockets work through the existing web infrastructure: the opening looks like normal HTTP traffic.

## The upgrade request

The client sends an HTTP GET with headers that signal the intent to switch protocols:

```
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

The `Upgrade: websocket` and `Connection: Upgrade` headers are the request to change protocols. The `Sec-WebSocket-Key` is a random value the client generates for this connection.

## The server response

If the server accepts, it replies with status `101 Switching Protocols` rather than the usual `200`:

```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

The `Sec-WebSocket-Accept` value is derived from the client key by a fixed algorithm. The client checks it to confirm the server really understood the WebSocket handshake and is not some unrelated service that happened to return 101.

## After the switch

Once the 101 is exchanged, the HTTP framing is done and the connection speaks the WebSocket protocol. The same socket now carries WebSocket message frames in both directions until either side closes it. No further HTTP requests are involved.

## Why this design

Starting as HTTP means WebSockets reuse ports 80 and 443, pass through most proxies and firewalls, and can share the same server and TLS setup as your web pages. It also lets the server authenticate the request using normal cookies and headers before agreeing to upgrade, so access control happens at a familiar layer.
