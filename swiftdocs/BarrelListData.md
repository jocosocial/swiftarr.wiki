# BarrelListData

Used to obtain a list of user-owned `Barrel` names and IDs.

``` swift
public struct BarrelListData: Content 
```

Returned by:

  - `GET /api/v3/user/barrels`

  - `GET /api/v3/user/barrels/seamonkey`

See `UserController.barrelsHandler(_:)`, `UserController.seamonkeyBarrelsHandler(_:)`.

## Inheritance

`Content`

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
