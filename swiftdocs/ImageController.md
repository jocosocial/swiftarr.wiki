# ImageController

``` swift
struct ImageController: APIRouteCollection 
```

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Initializers

### `init()`

``` swift
init() 
```

## Properties

### `imagesDirectory`

``` swift
let imagesDirectory: URL
```

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `getImage_FullHandler(_:)`

``` swift
func getImage_FullHandler(_ req: Request) throws -> Response 
```

### `getImage_ThumbnailHandler(_:)`

``` swift
func getImage_ThumbnailHandler(_ req: Request) throws -> Response 
```

### `getImageHandler(_:typeStr:)`

``` swift
func getImageHandler(_ req: Request, typeStr: String) throws -> Response 
```
