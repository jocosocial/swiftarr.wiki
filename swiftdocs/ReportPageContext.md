# ReportPageContext

``` swift
struct ReportPageContext : Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(_:twarrtID:)`

``` swift
init(_ req: Request, twarrtID: String) throws 
```

### `init(_:postID:)`

``` swift
init(_ req: Request, postID: String) throws 
```

### `init(_:forumID:)`

``` swift
init(_ req: Request, forumID: String) throws 
```

### `init(_:fezID:)`

``` swift
init(_ req: Request, fezID: String) throws 
```

## Properties

### `trunk`

``` swift
var trunk: TrunkContext
```

### `reportTitle`

``` swift
var reportTitle: String
```

### `reportFormAction`

``` swift
var reportFormAction: String
```

### `reportSuccessURL`

``` swift
var reportSuccessURL: String
```
