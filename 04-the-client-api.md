# The client API

In the browser you open a WebSocket by constructing a `WebSocket` object with a `ws://` or `wss://` URL, then you attach handlers for four events: open, message, error, and close. The API is small and event-driven, so nearly all your code lives in those handlers.

## Opening a connection

```
const ws = new WebSocket("wss://example.com/chat");

ws.onopen = () => {
  ws.send("hello");
};

ws.onmessage = (event) => {
  console.log("received", event.data);
};

ws.onclose = (event) => {
  console.log("closed", event.code, event.reason);
};

ws.onerror = (event) => {
  console.error("socket error", event);
};
```

The connection is not usable until `onopen` fires. Calling `send` before then throws, so queue outgoing messages until the socket is open if you need to send early.

## Sending and receiving

`ws.send(data)` transmits a message. The data can be a string, or binary as an `ArrayBuffer` or `Blob`. Incoming messages arrive as `event.data` in the `onmessage` handler. Since the protocol has no request-response pairing, you usually send JSON with a `type` field and switch on it:

```
ws.send(JSON.stringify({ type: "join", room: "general" }));
```

## Connection state

The `ws.readyState` property reports the lifecycle: `CONNECTING` (0), `OPEN` (1), `CLOSING` (2), and `CLOSED` (3). Checking `ws.readyState === WebSocket.OPEN` before sending avoids exceptions when the socket has dropped.

## Closing

Call `ws.close(code, reason)` to close cleanly. Code `1000` means a normal closure. The other side receives an `onclose` event with the code and reason, which lets both ends distinguish a deliberate shutdown from an unexpected drop and decide whether to reconnect.
