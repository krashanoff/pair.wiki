This (should) describe the basics of how the collaborative editor works.

# Frontend

CodeMirror instances in a React UI built in vanilla JS and packed with Snowpack.

Why CodeMirror? Because it's easier to use with Snowpack. That's about it.

Why Snowpack? Because it's faster.

Only notable point within the frontend code is its handling of websockets within a functional component:

```jsx
// Websocket for all communication.
const ws = useRef(null);

// Create a websocket to communicate to other
// editors if one does not exist already.
useEffect(() => {
  if (ws.current) return;

  ws.current = new WebSocket(`${SERVER_WEBSOCKET}/${params.id}?name=${name}`);
  ws.current.onopen = () => setSocketState(SOCKET_OK);
  ws.current.onclose = () => setSocketState(SOCKET_CLOSED);
  ws.current.onerror = () => setSocketState(SOCKET_ERR);
  // ...
```

# Backend

Arbiter for websocket sessions. Provides two endpoints:
* `POST /create`: Create a session.
* `GET[ws] /s/:id`: Connect to a session.

When a client connects to a session, they will cause the server to send a `IDENTIFY` packet to all connected clients.
All active clients will send an `IAM` packet in response.

A lot of the communication is done entirely in the frontend, which is atrocious for security and performance, which we don't like,
but easier to write, which we do like for purposes of this editor. Clients send packets of the following form down their websocket
to the server, which then forwards the same packet to every other connected client:

```json
{
  "type": "SOME_EVENT_TYPE",
  "name": "EVENT_CREATOR"  /* ...some other parts of the message. */
}
```

## Event Types
* `IAM`: Someone is announcing their presence. Forwarded to all clients.
* `LEAVE`: Someone left. Forwarded to all clients.
* `WRITE`: Someone wrote to their own editor or someone else's editor.
* `TRYWRITE`: Someone wants to write to another editor. Acknowledged by the server and relayed to clients as a `WRITE` if accepted.

What this means is that when all active clients send an `IAM` packet, they update their existing cache of connected users. When one active client sends a `WRITE`, it isn't acknowledged by even its own version of the editor until it is cleared to the server.