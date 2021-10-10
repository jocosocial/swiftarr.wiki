# SeaMonkey

Returned by `Barrel`s as a unit representing a user.

``` swift
public struct SeaMonkey: Content 
```

## Inheritance

`Content`

## Initializers

### `init(user:)`

``` swift
init(user: User) throws 
```

### `init(header:)`

``` swift
init(header: UserHeader) 
```

## Properties

### `userID`

The user's ID.

``` swift
var userID: UUID
```

### `username`

The user's username.

``` swift
var username: String
```

### `Blocked`

``` swift
static var Blocked: SeaMonkey 
```

### `Available`

``` swift
static var Available: SeaMonkey 
```
