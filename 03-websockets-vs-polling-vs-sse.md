# WebSockets vs polling vs SSE

Use WebSockets when both sides need to send frequently and latency matters, use server-sent events when the server only needs to push to the client, and use plain polling when updates are rare and simplicity wins. The choice comes down to direction of data flow and how often it changes.

## Polling

Polling means the client repeatedly asks the server for updates on a timer, for example every few seconds. It is the simplest option and works on any HTTP stack, but it wastes requests when nothing changed and adds latency equal to the polling interval. Long polling is a variant where the server holds the request open until it has something to send, which cuts latency but ties up a connection and still involves a new request per message. Polling is fine for low-frequency data like a status that updates every few minutes.

## Server-sent events

Server-sent events (SSE) give you a one-way stream from server to client over a single long-lived HTTP response, using the browser `EventSource` API. The server keeps the connection open and writes messages as they occur. SSE is simpler than WebSockets, runs over plain HTTP, and reconnects automatically. Its limit is that it is one-directional: the client cannot send over the same channel, so client-to-server messages still go as separate HTTP requests. SSE also carries text only, not binary. It is ideal for live feeds, notifications, and dashboards where the client mostly listens.

## WebSockets

WebSockets are the right tool when the client and server both send often, or when you need binary frames or the lowest latency in both directions. Chat, collaborative editing, multiplayer games, and trading interfaces fit this. The cost is complexity: you manage the connection lifecycle, reconnection, and scaling yourself, none of which HTTP handles for you.

## A quick rule

If the data only flows server to client and is text, start with SSE. If both sides send frequently or you need binary, use WebSockets. If updates are infrequent and you value the simplest possible setup, plain polling is often enough. Reaching for WebSockets by default adds machinery you may not need.
