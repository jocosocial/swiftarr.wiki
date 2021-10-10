# UserHeader

Used to obtain a user's current header information (name and image) for attributed content.

``` swift
public struct UserHeader: Content 
```

Returned by:

  - `GET /api/v3/users/ID/header`

  - `GET /api/v3/client/user/headers/since/DATE`

See `UsersController.headerHandler(_:)`, `ClientController.userHeadersHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(user:)`

``` swift
init(user: User) throws 
```

## Properties

### `userID`

The user's ID.

``` swift
var userID: UUID
```

### `username`

The user's username.

``` swift
var username: String
```

### `displayName`

The user's displayName.

``` swift
var displayName: String?
```

### `userImage`

The user's avatar image.

``` swift
var userImage: String?
```

### `Blocked`

``` swift
static var Blocked: UserHeader 
```
