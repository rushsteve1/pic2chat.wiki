**Status: Draft**

The client-server protocol used by Pic2Chat is a JSON-based protocol over a socket connection.
Messages MUST adhere to [RFC 8259](https://tools.ietf.org/html/rfc8259) and other relevant JSON
specifications.

All strings SHOULD be delimited with double quotation marks `"`.
Special characters in strings MUST be properly escaped.
Strings MUST be in [UTF-8 Encoding](https://tools.ietf.org/html/rfc3629).
Keys in JSON maps MUST also be in quotes and follow the above recommendation.

Terminology in this document adheres to [RFC 2119](https://tools.ietf.org/html/rfc2119).

# Specification

The client and server MUST be connected via a socket connection of some variety,
and it is RECOMMENDED that this connection be a
[Websocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
connection adhering to [RFC-6455](https://tools.ietf.org/html/rfc6455)
though other socket types MAY be used if desired, at the implementer's
discretion.

The primary purpose of the server is to validate and relay messages created
by one client to all other relevant clients.

Each message consists of a JSON map with AT MOST one specified key
(usually 1 lowercase character) which is used to identify the message type.
Thus each message type may be identified by checking the presence of
this specific key. This is referred to as the "identifier key".

The identifier key should have an associated value and MUST NOT be undefined
nor null. This value is referred to as the "payload".

Messages are not acknowledged directly, instead a heartbeat mechanism
ensures connection health. Due to all messages being regarded as heartbeats
this provides largely the same function.

## Heartbeat

**Identifier Key**: N/A

**Direction**: Client A -> Server -> Client A

Heartbeat messages contain no keys and no values, they are a bare JSON object `{}`.

Other message formats also count as heartbeats, and implementations MUST only check
that the message was a JSON object to determine if it was a valid heartbeat.
As such all messages should be considered valid heartbeats.

Heartbeats originate at the client, and the server must respond with a return heartbeat
message. Since all other forms of message count as a heartbeat, the server
MUST respond to all messages with a heartbeat message.

The exact timing of heartbeat messages and the associated timeouts and user warnings
is left up to the implementer. But the following general guidelines SHOULD be maintained:

- A heartbeat should be attempted approximately every 10 seconds
- The timeout before reporting an error should be no less than 30 seconds
- Heartbeat responses should be made as soon as possible

## Join

**Identifier Key**: `j`

**Direction**: Client A -> Server -> Clients B,C,...

When a user wishes to join a room the client sends the join message.

The payload MUST be a JSON array containing either:
- Two string values, the first being a string unique identifier for the room,
  and the second being that is a unique identifier for the user.
- Three string values, the first being a string unique identifier for the room,
  the second being that is a unique identifier for the user,
  and the third being an string that MAY be used as a display name
  for the user.

### Example
```json
{ "j": ["room identifier", "user identifier"] }
```
```json
{ "j": ["room identifier", "user identifier", "display name"] }
```

## Leave

**Identifier Key**: `l`

**Direction**: Client A -> Server -> Clients B,C,...

When the user wishes to leave a room the client send the leave message.

The payload MUST be an array of two members of string values that
contains the unique room identifier and the unique identifier
of the user that was given in the join message.

What happens when a leave message is sent before the join message is
left up to the implementer, but it is suggested that the error is either
silent or results in the server sending an error message.

### Example
```json
{ "l": ["room identifier", "user identifier"]}
```

## User Messages

**Identifier Key**: `m`

**Direction**: Client A -> Server -> Clients B,C,...

When the user sends a text or image message.

Payloads sent by users MUST adhere to the
[Pic2Chat Message Format specification](Message-Format).

### Example
```json
{
  "m": [
    1601166503541,
    "steven",
    "ed076287532e86365e841e92bfc50d8c",
    "Hello World!"
  ]
}
```

See the message format specification link above for more examples of user messages.

## Errors

**Identifier Key**: `e`

**Direction**: Server -> Client

The payload of an error message MUST be some kind of description of the
error. Whether that be a text message or an error code is left to
the implementer's discretion.

### Example
```json
{ "e": "error message" }
```