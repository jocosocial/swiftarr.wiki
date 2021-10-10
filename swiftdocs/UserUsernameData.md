# UserUsernameData

Used to change a user's username.

``` swift
public struct UserUsernameData: Content 
```

Required by: `POST /api/v3/user/username`

See `UserController.usernameHandler(_:data:)`.

## Inheritance

`Content`, `RCFValidatable`

## Properties

### `username`

The user's desired new username.

``` swift
var username: String
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
