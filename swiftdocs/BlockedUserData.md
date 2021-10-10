# BlockedUserData

Used to obtain the user's list of blocked users.

``` swift
public struct BlockedUserData: Content 
```

Returned by: `GET /api/v3/user/blocks`

See `UserController.blocksHandler(_:)`.

## Inheritance

`Content`

## Properties

### `name`

The name of the barrel.

``` swift
let name: String
```

### `blockedUsers`

The blocked `User`s.

``` swift
var blockedUsers: [UserHeader]
```
