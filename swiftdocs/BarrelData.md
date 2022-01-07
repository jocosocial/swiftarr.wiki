# BarrelData

Used to return the contents of a user-owned `.seamonkey` or `.userWords` `Barrel`.

``` swift
public struct BarrelData: Content 
```

Returned by:

  - `POST /api/v3/user/barrel`

  - `GET /api/v3/user/barrels/ID`

  - `POST /api/v3/user/barrels/ID/add/STRING`

  - `POST /api/v3/user/barrels/ID/remove/STRING`

  - `POST /api/v3/user/barrels/ID/rename/STRING`

See `UserController.createBarrelHandler(_:data:)`, `UserController.barrelHandler(_:)`,
`UserController.barrelAddHandler(_:)`, `UserController.barrelRemoveHandler(_:)`,
`UserController.renameBarrelHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(barrel:users:)`

``` swift
init(barrel: Barrel, users: [User]? = nil) throws 
```

## Properties

### `barrelID`

The barrel's ID.

``` swift
let barrelID: UUID
```

### `name`

The name of the barrel.

``` swift
let name: String
```

### `seamonkeys`

The barrel's `UserHeader` contents.

``` swift
var seamonkeys: [UserHeader]
```

### `stringList`

An optional list of strings.

``` swift
var stringList: [String]?
```
