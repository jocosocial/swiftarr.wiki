# UserCreateData

Used to create a new account or sub-account.

``` swift
struct UserCreateData: Content 
```

Required by:

  - `POST /api/v3/user/create`

  - `POST /api/v3/user/add`

See `UserController.createHandler(_:data:)`, `UserController.addHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `username`

The user's username.

``` swift
var username: String
```

### `password`

The user's password.

``` swift
var password: String
```

### `verification`

Optional verification code. If set, must be a valid code. On success, user will be created with .verified access level, consuming this code.
See `/api/v3/user/verify`

``` swift
var verification: String?
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
