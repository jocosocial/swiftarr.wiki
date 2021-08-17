# UserPasswordData

Used to change a user's password. Even when already logged in, users need to provide their current password to set a new password.

``` swift
struct UserPasswordData: Content 
```

Required by: `POST /api/v3/user/password`

See `UserController.passwordHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `currentPassword`

The user's current password.

``` swift
var currentPassword: String
```

### `newPassword`

The user's desired new password.

``` swift
var newPassword: String
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
