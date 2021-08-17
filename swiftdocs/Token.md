# Token

A `Token` model associates a randomly generated string with a `User`.

``` swift
final class Token: Model 
```

A Token is generated upon each login, and revoked by deletion upon each logout.
The `.token` value is used in between those events in an HTTP Bearer Authorization
header field to authenticate the user sending API requests. There is no
identifying user info in a `.token`; the association to a specific `User` is
done internally on the API server through this model.

## Inheritance

`Model`, `ModelTokenAuthenticatable`

## Initializers

### `init()`

``` swift
init() 
```

### `init(token:user:)`

Initializes a new Token.

``` swift
init(token: String, user: User) throws 
```

#### Parameters

  - token: The generated token string.
  - user: The `User` associated to the token.

## Properties

### `valueKey`

Required key for HTTP Bearer Authorization token.

``` swift
static let valueKey = \Token.$token
```

### `userKey`

``` swift
static let userKey = \Token.$user
```

### `isValid`

``` swift
var isValid: Bool 
```

### `schema`

``` swift
static let schema = "tokens"
```

### `id`

The Token's ID, provisioned automatically.

``` swift
@ID(key: .id) var id: UUID?
```

### `token`

The generated token value.

``` swift
@Field(key: "token") var token: String
```

### `user`

The `User` associated to the Token.

``` swift
@Parent(key: "user") var user: User
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

## Methods

### `generate(for:length:)`

Creates a new random Token.

``` swift
static func generate(for user: User, length: Int = 16) throws -> Token 
```

#### Parameters

  - user: The `User` to be associated with this `Token`.
  - length: Desired length of token data, defaults to 16.

#### Returns

A `Token` object.
