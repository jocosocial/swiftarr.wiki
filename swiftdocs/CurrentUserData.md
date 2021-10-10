# CurrentUserData

Used to obtain the current user's ID, username and logged-in status.

``` swift
public struct CurrentUserData: Content 
```

Returned by: `GET /api/v3/user/whoami`

See `UserController.whoamiHandler(_:).`

## Inheritance

`Content`

## Properties

### `userID`

The currrent user's ID.

``` swift
let userID: UUID
```

### `username`

The current user's username.

``` swift
let username: String
```

### `isLoggedIn`

Whether the user is currently logged in.

``` swift
var isLoggedIn: Bool
```
