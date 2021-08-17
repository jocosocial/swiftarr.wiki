# TestController

The collection of `/api/v3/test/*` route endpoints and handler functions for unit
testing and benchmarking purposes.

``` swift
struct TestController: APIRouteCollection 
```

> 

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `getUsersHandler(_:)`

`GET /api/v3/test/getusers`

``` swift
func getUsersHandler(_ req: Request) throws -> EventLoopFuture<[User]> 
```

Returns the first 10 users in the database.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

An array of at most the first 10 `User` models in the database.

### `getRegistrationCodesHandler(_:)`

`GET /api/v3/test/getregistrationcodes`

``` swift
func getRegistrationCodesHandler(_ req: Request) throws -> EventLoopFuture<[RegistrationCode]> 
```

Returns an array of all stored `RegistrationCode` models. If called in a production
environment, the actual codes are sanitized before return.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

An array of the `RegistrationCoe` models in the databases.
