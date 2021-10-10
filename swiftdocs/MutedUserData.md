# MutedUserData

Used to obtain the user's list of muted users.

``` swift
public struct MutedUserData: Content 
```

Returned by: `GET /api/v3/user/mutes`

See `UserController.mutesHandler(_:)`.

## Inheritance

`Content`

## Properties

### `name`

The name of the barrel.

``` swift
let name: String
```

### `mutedUsers`

The muted `User`s.

``` swift
var mutedUsers: [UserHeader]
```
