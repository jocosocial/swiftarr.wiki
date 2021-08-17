# UserRecoveryData

Used to attempt to recover an account in a forgotten-password type scenario.

``` swift
struct UserRecoveryData: Content 
```

Required by: `POST /api/v3/auth/recovery`

See `AuthController.recoveryHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `username`

The user's username.

``` swift
var username: String
```

### `recoveryKey`

The string to use – any one of:​ password / registration key / recovery key.

``` swift
var recoveryKey: String
```

### `newPassword`

The new password to set for the account.

``` swift
var newPassword: String
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
