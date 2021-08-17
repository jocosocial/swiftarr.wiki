# RegistrationCode

A `RegistrationCode` associates a specific pre-generated code with a specific `User`
account, as well as tracks when the association occurred.

``` swift
final class RegistrationCode: Model 
```

To maintain accountability for conduct on Twit-arr, a user must first register their
primary account before gaining the ability to post any content, either public or private.
This is done with a unique registration code provided to each participant by Management.
The full set of codes (which contain no identifying information) is provided to the
Twit-arr admins prior to the event, and they are loaded by a `Migration` during system
startup.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(user:code:)`

Initializes a new RegistrationCode.

``` swift
init(user: User? = nil, code: String) 
```

#### Parameters

  - user: The `User` to which the code is associated, `nil` if not yet assigned.
  - code: The registration code string.

## Properties

### `schema`

``` swift
static let schema = "registrationcodes"
```

### `id`

The registration code's ID, provisioned automatically.

``` swift
@ID(key: .id) var id: UUID?
```

### `code`

The registration code, normalized to lowercase without spaces.

``` swift
@Field(key: "code") var code: String
```

### `updatedAt`

Timestamp of the model's last update, set automatically.
Used to track when the code was assigned.

``` swift
@Timestamp(key: "updated_at", on: .update) var updatedAt: Date?
```

### `user`

The User to which this code is associated, if any.

``` swift
@OptionalParent(key: "user") var user: User?
```
