# What WebSockets are

A WebSocket is a persistent, full-duplex connection between a browser (or any client) and a server, kept open so both sides can send messages whenever they want. Unlike a normal HTTP request, which is one round trip that closes when the response arrives, a WebSocket stays open and carries many messages in both directions over one connection.

## Full-duplex and persistent

Full-duplex means both the client and the server can send at the same time, independently. Persistent means the connection is established once and reused, rather than opened and closed per message. This combination is the whole point: the server can push a message to the client the instant something happens, and the client can push back, without either side polling or reconnecting.

## The problem it solves

Plain HTTP is request-response and client-driven: the server cannot speak until the client asks. For live features this is awkward. To show a new chat message you would have to keep asking the server "anything new?" over and over. WebSockets remove the asking. The channel is always open, so a new message, price tick, or game update travels to the client immediately, with no request to trigger it.

## What travels over it

After the connection opens, the two sides exchange discrete messages, which can be text (typically JSON) or binary. The protocol frames these messages for you, so you send and receive whole messages rather than a raw byte stream. There is no built-in notion of a request paired with a response; it is just messages flowing, and any request-response pattern you want is something you design on top.

## The address scheme

WebSocket URLs use their own schemes: `ws://` for plain and `wss://` for TLS-encrypted, mirroring `http://` and `https://`. In production you should always use `wss://`, both for security and because many networks and proxies block or interfere with unencrypted WebSocket traffic. The `wss://` connection rides over the same port 443 as HTTPS, which helps it pass through firewalls.
