# CreatedUserData

Used to return a newly created account's ID, username and recovery key.

``` swift
public struct CreatedUserData: Content 
```

Returned by: `POST /api/v3/user/create`

See `UserController.createHandler(_:data:).`

## Inheritance

`Content`

## Properties

### `userID`

The newly created user's ID.

``` swift
let userID: UUID
```

### `username`

The newly created user's username.

``` swift
let username: String
```

### `recoveryKey`

The newly created user's recoveryKey.

``` swift
let recoveryKey: String
```
