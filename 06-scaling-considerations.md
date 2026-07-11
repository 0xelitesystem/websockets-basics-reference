# Scaling considerations

WebSockets scale differently from HTTP because the connections are long-lived and stateful, so a server holds thousands of open connections at once instead of handling quick, independent requests. This changes how you load balance, how servers talk to each other, and how much memory each machine needs.

## Sticky connections

A WebSocket stays pinned to the one server that accepted its handshake for its whole life. A load balancer must route the initial upgrade and keep that client on the same backend, which usually means enabling sticky sessions or hashing by connection. The balancer also has to understand the `Upgrade` header and allow long-lived connections rather than timing them out like short HTTP requests.

## Broadcasting across servers

The hard problem appears when you run more than one server. A message from a client on server A may need to reach clients connected to server B. Since those clients are not on server A, the servers need a shared channel to relay messages. This is commonly a publish-subscribe backplane such as Redis pub/sub or a message broker: each server publishes events and subscribes to the ones its clients care about, so a message fans out to every server holding a relevant connection.

## Resource limits

Every open connection consumes a file descriptor and some memory on the server, whether or not it is actively sending. Idle connections are not free. Capacity is measured in concurrent connections, so you tune operating system limits on file descriptors, watch memory per connection, and plan horizontal scaling around connection count rather than requests per second.

## Failure and reconnection storms

When a server restarts or a deploy happens, every connection it held drops at once, and all those clients try to reconnect together. Without backoff and jitter on the client, this reconnection storm can overwhelm the remaining servers. Plan for graceful draining on deploys, spread reconnections out, and make sure clients can resume cleanly, because at scale a mass reconnect is a routine event, not a rare one.
