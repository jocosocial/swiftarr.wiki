# BarrelCreateData

Used to create a new user-owned `.seamonkey` or `.userWords` `Barrel`.

``` swift
struct BarrelCreateData: Content 
```

Required by: `POST /api/v3/user/barrel`

See `UserController.createBarrelHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `name`

The name of the barrel.

``` swift
var name: String
```

### `uuidList`

An optional list of model UUIDs.

``` swift
var uuidList: [UUID]?
```

### `stringList`

An optional list of strings.

``` swift
var stringList: [String]?
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
