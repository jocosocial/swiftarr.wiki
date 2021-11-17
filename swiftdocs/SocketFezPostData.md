# SocketFezPostData

FezPostData, modified to be easier for sockets.

``` swift
struct SocketFezPostData: Content 
```

Fez and Seamail socket clients will receive this message as a JSON string when a user posts in the fez/seamail. Posts made by a user
will be reflected back to them via this socket. If a user is logged on from 2 clients and both have open sockets, both clients will see the
socket message when the user posts a new message from one of the clients.
Each struct contains the UserHeader of the poster instead of the author's UUID; this way clients (okay, the javascript web client) can
format the post without additional requests.

Note: Fezzes have other state changes that don't currently have websocket notifications. Your socket message handler should gracefully
handle the possibility that you receive a message that doesn't fit any of the currently documented message structs.

See:

  - `WS /api/v3/fez/:fezID/socket`

## Inheritance

`Content`

## Initializers

### `init(post:author:)`

``` swift
init(post: FezPostData, author: UserHeader) 
```

### `init(post:author:)`

``` swift
init(post: FezPost, author: UserHeader) throws 
```

## Properties

### `postID`

``` swift
var postID: Int
```

### `author`

``` swift
var author: UserHeader
```

### `text`

``` swift
var text: String
```

### `timestamp`

``` swift
var timestamp: Date
```

### `image`

``` swift
var image: String?
```
