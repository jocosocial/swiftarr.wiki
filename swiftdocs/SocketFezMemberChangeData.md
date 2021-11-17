# SocketFezMemberChangeData

Informs Fez WebSocket clients of a change in Fez membership.

``` swift
struct SocketFezMemberChangeData: Content 
```

If joined is FALSE, the user has left the fez. Although seamail sockets use the same endpoint (seamail threads are Fezzes internally),
this mesage will never be sent to Seamail threads as membership is fixed at creation time.

Fez socket message handlers will receive this message as a JSON string when a user joins/leaves the fez, or is added/removed by the fez owner.

See:

  - `WS /api/v3/fez/:fezID/socket`

## Inheritance

`Content`

## Properties

### `user`

``` swift
var user: UserHeader
```

### `joined`

``` swift
var joined: Bool
```
