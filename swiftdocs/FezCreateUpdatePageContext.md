# FezCreateUpdatePageContext

``` swift
struct FezCreateUpdatePageContext : Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(_:fezToUpdate:)`

``` swift
init(_ req: Request, fezToUpdate: FezData? = nil) throws 
```

## Properties

### `trunk`

``` swift
var trunk: TrunkContext
```

### `fez`

``` swift
var fez: FezData?
```

### `pageTitle`

``` swift
var pageTitle: String
```

### `fezTitle`

``` swift
var fezTitle: String = ""
```

### `fezLocation`

``` swift
var fezLocation: String = ""
```

### `fezType`

``` swift
var fezType: String = ""
```

### `startTime`

``` swift
var startTime: Date?
```

### `minutes`

``` swift
var minutes: Int = 0
```

### `minPeople`

``` swift
var minPeople: Int = 0
```

### `maxPeople`

``` swift
var maxPeople: Int = 0
```

### `info`

``` swift
var info: String = ""
```

### `formAction`

``` swift
var formAction: String
```

### `submitButtonTitle`

``` swift
var submitButtonTitle: String = "Create"
```
