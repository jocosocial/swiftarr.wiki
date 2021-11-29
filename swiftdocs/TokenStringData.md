# TokenStringData

Used to return a token string for use in HTTP Bearer Authentication.

``` swift
public struct TokenStringData: Content 
```

Clients can use the `userID` field  to validate the user that logged in matches the user they *thiought* was logging in.
This guards against a situation where one user changes their username to the previous username value
of another user. A client using `/client/user/updates/since` could end up associating a login with the wrong
`User` because they were matching on `username` instead of `userID`.  That is, a user picks a username and logs in
with their own password. Their client has a (out of date) stored User record, for a different user, that had the same username.

Returned by:

  - `POST /api/v3/auth/login`

  - `POST /api/v3/auth/recovery`

See `AuthController.loginHandler(_:)` and `AuthController.recoveryHandler(_:data:)`.

## Inheritance

`Content`

## Initializers

### `init(accessLevel:token:)`

Creates a `TokenStringData` from a `UserAccessLevel` and a `Token`. The Token must be associated with a `User`,
but the User object does not need to be attached.

``` swift
init(accessLevel: UserAccessLevel, token: Token) 
```

### `init(user:token:)`

Creates a `TokenStringData` from a `User` and a `Token`. The Token must be associated with  the user,
but the User object does not need to be attached.

``` swift
init(user: User, token: Token) throws 
```

### `init?(cacheUser:)`

``` swift
init?(cacheUser: UserCacheData) 
```

## Properties

### `userID`

The user ID of the newly logged in user.

``` swift
var userID: UUID
```

### `accessLevel`

The user's access level.

``` swift
var accessLevel: UserAccessLevel
```

### `token`

The token string.

``` swift
let token: String
```
