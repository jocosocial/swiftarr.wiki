# UserVerifyData

Used to verify (register) a created but `.unverified` primary account.

``` swift
struct UserVerifyData: Content 
```

Required by: `POST /api/v3/user/verify`

See `UserController.verifyHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `verification`

The registration code provided to the user.

``` swift
var verification: String
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
