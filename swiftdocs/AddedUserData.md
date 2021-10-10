# AddedUserData

Used to return a newly created sub-account's ID and username.

``` swift
public struct AddedUserData: Content 
```

Returned by: `POST /api/v3/user/add`

See `UserController.addHandler(_:data:)`.

## Inheritance

`Content`

## Properties

### `userID`

The newly created sub-account's ID.

``` swift
let userID: UUID
```

### `username`

The newly created sub-account's username.

``` swift
let username: String
```
