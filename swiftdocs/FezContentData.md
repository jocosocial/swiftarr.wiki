# FezContentData

Used to create or update a `FriendlyFez`.

``` swift
struct FezContentData: Content 
```

Required by:

  - `POST /api/v3/fez/create`

  - `POST /api/v3/fez/ID/update`

See: `FezController.createHandler(_:data:)`, `FezController.updateHandler(_:data:)`.

## Inheritance

`Content`, [`RCFValidatable`](/swiftdocs/RCFValidatable)

## Properties

### `fezType`

The `FezType` .label of the fez.

``` swift
var fezType: FezType
```

### `title`

The title for the FriendlyFez.

``` swift
var title: String
```

### `info`

A description of the fez.

``` swift
var info: String
```

### `startTime`

The starting time for the fez.

``` swift
var startTime: Date?
```

### `endTime`

The ending time for the fez.

``` swift
var endTime: Date?
```

### `location`

The location for the fez.

``` swift
var location: String?
```

### `minCapacity`

The minimum number of seamonkeys needed for the fez.

``` swift
var minCapacity: Int
```

### `maxCapacity`

The maximum number of seamonkeys for the fez.

``` swift
var maxCapacity: Int
```

### `initialUsers`

Users to add to the fez upon creation. The creator is always added as the first user.

``` swift
var initialUsers: [UUID]
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
