# UserSearch

Used to broad search for a user based on any of their name fields.

``` swift
public struct UserSearch: Content 
```

Returned by:

  - `GET /api/v3/users/match/allnames/STRING`

  - `GET /api/v3/client/usersearch`

See `UsersController.matchAllNamesHandler(_:)`, `ClientController.userSearchHandler(_:)`.

## Inheritance

`Content`

## Properties

### `userID`

The user's ID.

``` swift
var userID: UUID
```

### `userSearch`

The user's composed displayName + username + realName.

``` swift
var userSearch: String
```
