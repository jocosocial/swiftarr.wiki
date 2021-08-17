# SiteControllerUtils

``` swift
protocol SiteControllerUtils 
```

## Default Implementations

### `categoryIDParam`

``` swift
var categoryIDParam: PathComponent 
```

### `twarrtIDParam`

``` swift
var twarrtIDParam: PathComponent 
```

### `forumIDParam`

``` swift
var forumIDParam: PathComponent 
```

### `postIDParam`

``` swift
var postIDParam: PathComponent 
```

### `fezIDParam`

``` swift
var fezIDParam: PathComponent 
```

### `userIDParam`

``` swift
var userIDParam: PathComponent 
```

### `eventIDParam`

``` swift
var eventIDParam: PathComponent 
```

### `reportIDParam`

``` swift
var reportIDParam: PathComponent 
```

### `modStateParam`

``` swift
var modStateParam: PathComponent 
```

### `announcementIDParam`

``` swift
var announcementIDParam: PathComponent 
```

### `apiQuery(_:endpoint:method:defaultHeaders:passThroughQuery:beforeSend:)`

``` swift
func apiQuery(_ req: Request, endpoint: String, method: HTTPMethod = .GET, defaultHeaders: HTTPHeaders? = nil,
			passThroughQuery: Bool = true,
			beforeSend: (inout ClientRequest) throws -> () = { _ in }) -> EventLoopFuture<ClientResponse> 
```

### `getOpenRoutes(_:)`

``` swift
func getOpenRoutes(_ app: Application) -> RoutesBuilder 
```

### `getGlobalRoutes(_:)`

``` swift
func getGlobalRoutes(_ app: Application) -> RoutesBuilder 
```

### `getPrivateRoutes(_:)`

``` swift
func getPrivateRoutes(_ app: Application) -> RoutesBuilder 
```

### `dateFromW3DatetimeString(_:)`

``` swift
func dateFromW3DatetimeString(_ dateStr: String) -> Date? 
```

## Requirements

### categoryIDParam

``` swift
var categoryIDParam: PathComponent 
```

### twarrtIDParam

``` swift
var twarrtIDParam: PathComponent 
```

### forumIDParam

``` swift
var forumIDParam: PathComponent 
```

### postIDParam

``` swift
var postIDParam: PathComponent 
```

### fezIDParam

``` swift
var fezIDParam: PathComponent 
```

### userIDParam

``` swift
var userIDParam: PathComponent 
```

### eventIDParam

``` swift
var eventIDParam: PathComponent 
```

### reportIDParam

``` swift
var reportIDParam: PathComponent 
```

### modStateParam

``` swift
var modStateParam: PathComponent 
```

### announcementIDParam

``` swift
var announcementIDParam: PathComponent 
```

### registerRoutes(\_:​)

``` swift
func registerRoutes(_ app: Application) throws
```

### apiQuery(\_:​endpoint:​method:​defaultHeaders:​passThroughQuery:​beforeSend:​)

``` swift
func apiQuery(_ req: Request, endpoint: String, method: HTTPMethod, defaultHeaders: HTTPHeaders?, passThroughQuery: Bool,
			beforeSend: (inout ClientRequest) throws -> ()) -> EventLoopFuture<ClientResponse>
```
