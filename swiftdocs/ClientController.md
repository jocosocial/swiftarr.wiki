# ClientController

The collection of `/api/v3/client/*` route endpoints and handler functions that provide
bulk retrieval services for registered API clients.

``` swift
struct ClientController: APIRouteCollection 
```

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `userSearchHandler(_:)`

`GET /api/v3/client/usersearch`

``` swift
func userSearchHandler(_ req: Request) throws -> EventLoopFuture<[UserSearch]> 
```

Retrieves all `UserProfile.userSearch` values, returning an array of precomposed
`.userSearch` strings in `UserSearch` format. The intended use for this data
is to efficiently isolate a particular user in an auto-complete type scenario, using
**all** of the `.displayName`, `.username` and `.realName` profile fields.

> 

#### Throws

400 error if no valid date string provided. 401 error if the required header is missing or invalid. 403 error if user is not a registered client.

#### Returns

An array of  [[​UserSearch]] containing the ID and `.userSearch` string values of all users, sorted by username.

### `userUpdatesHandler(_:)`

`GET /api/v3/client/user/updates/since/DATE`

``` swift
func userUpdatesHandler(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Retrieves the `UserHeader` of all users with a `.profileUpdatedAt` timestamp later
than the specified date. The `DATE` parameter is a string, and may be provided in
either of two formats:

  - a string literal `Double` (e.g. "1574364935" or "1574364935.88991")

  - an ISO 8601 `yyyy-MM-dd'T'HH:mm:ssZ` string (e.g. "2019-11-21T05:31:28Z")

The second format is precisely what is returned in `swiftarr` JSON responses, while
the numeric form makes for a prettier URL.

> 

#### Parameters

  - Date: in URL path. See above for formats.

#### Throws

400 error if no valid date string provided. 401 error if the required header is missing or invalid. 403 error if user is not a registered client.

#### Returns

An array of [[​UserHeader]] containing all updated users.

### `prometheusMetricsSource(_:)`

`GET /api/v3/client/metrics`

``` swift
func prometheusMetricsSource(_ req: Request) -> EventLoopFuture<String> 
```

For use with [Prometheus](https://prometheus.io), a server metrics package. When a Prometheus server process
is connected, it will poll this endpoint for metrics updates. You can then view Swiftarr metrics data with charts and graphs in a web page served
by Prometheus.

> 

#### Throws

400 error if no valid date string provided. 401 error if the required header is missing or invalid. 403 error if user is not a registered client.

#### Returns

Data about what requests are being called, how long they take to complete, how the databases are doing, what the server's CPU utilization is, plus a bunch of other metrics data. All the data is in some opaquish Prometheus format.
