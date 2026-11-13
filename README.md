# WebSockets Basics

A plain-language reference on WebSockets: the protocol that gives a web page a persistent, two-way connection to a server. It covers what a WebSocket is, how the connection starts as an HTTP request and upgrades, when to reach for it instead of polling or server-sent events, the browser client API, keeping connections alive with ping and pong, and what changes when you scale to many servers.

## The core idea

A WebSocket is a persistent, full-duplex connection between a client and a server over a single TCP connection, so either side can send messages at any time without a new request. It starts as an ordinary HTTP request carrying an `Upgrade: websocket` header, and once the server agrees, the same connection switches to the WebSocket protocol and stays open. This is what makes live features (chat, dashboards, multiplayer, notifications) feel instant, because the server can push data the moment it has it instead of waiting for the client to ask.

## What is inside

- [01-what-websockets-are.md](01-what-websockets-are.md) the persistent, two-way connection in plain terms.
- [02-the-handshake.md](02-the-handshake.md) how an HTTP request upgrades into a WebSocket.
- [03-websockets-vs-polling-vs-sse.md](03-websockets-vs-polling-vs-sse.md) choosing between WebSockets, polling, and server-sent events.
- [04-the-client-api.md](04-the-client-api.md) the browser WebSocket object and its events.
- [05-keepalive-and-reconnection.md](05-keepalive-and-reconnection.md) ping, pong, timeouts, and reconnecting cleanly.
- [06-scaling-considerations.md](06-scaling-considerations.md) what breaks when one server becomes many.

## The stance

This reference treats WebSockets as the right tool for genuinely bidirectional, low-latency messaging, and as overkill for one-way or infrequent updates where server-sent events or plain HTTP are simpler. It favors understanding the connection lifecycle, because most production pain (dropped connections, scaling, reconnection) lives there rather than in the initial API call.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright RBL Industries LLC 2026.
