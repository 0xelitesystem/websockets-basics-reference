# Keepalive and reconnection

WebSocket connections drop silently, so you keep them alive with ping and pong frames and you rebuild them with reconnection logic. A connection can die without either side getting a clean close event, for example when a laptop sleeps or a network switches, and detecting that is your job.

## Ping and pong

The WebSocket protocol defines control frames called ping and pong. One side sends a ping, the other must answer with a pong. This serves two purposes: it proves the connection is still alive, and it keeps intermediaries (proxies, load balancers) from closing an idle connection they think is dead. In the browser, ping and pong are handled automatically and are not exposed to your JavaScript, so heartbeats you control are usually implemented as your own application-level messages on a timer.

## Detecting a dead connection

Because a drop can be silent, rely on a heartbeat rather than trusting `onclose` to always fire. Send a small message on an interval and expect a reply within a timeout. If the reply does not arrive, treat the connection as dead, close it explicitly, and reconnect:

```
let alive = true;
setInterval(() => {
  if (!alive) { ws.close(); return; }
  alive = false;
  ws.send(JSON.stringify({ type: "ping" }));
}, 30000);
// set alive = true when a pong message arrives
```

## Reconnecting with backoff

When a connection closes unexpectedly, reconnect, but not instantly and not in a tight loop, which would hammer a struggling server. Use exponential backoff with a cap and a little randomness (jitter):

```
let delay = 1000;
function reconnect() {
  setTimeout(connect, delay);
  delay = Math.min(delay * 2, 30000);
}
```

Reset the delay back to its start once a connection succeeds and stays up.

## Resuming state

Reconnecting gives you a fresh connection with no memory of the old one. If message order or delivery matters, the client should track the last message it saw and tell the server on reconnect so the server can resend anything missed. WebSockets do not do this for you; guaranteed delivery is something you design.
