# AdminController

The collection of `/api/v3/admin` route endpoints and handler functions related to admin tasks.

``` swift
struct AdminController: APIRouteCollection 
```

All routes in this group should be restricted to users with administrator priviliges. This controller returns data of
a privledged nature, and has control endpoints for setting overall server state.

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `addDailyThemeHandler(_:)`

`POST /api/v3/admin/dailytheme/create`

``` swift
func addDailyThemeHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Creates a new daily theme for a day of the cruise (or some other day). The 'day' field is unique, so attempts to create a new record
with the same day as an existing record will fail--instead, you probably want to edit the existing DailyTheme for that day.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 201 Created` if the theme was added successfully.

### `editDailyThemeHandler(_:)`

`POST /api/v3/admin/dailytheme/ID/edit`

``` swift
func editDailyThemeHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Edits an existing daily theme. Passing nil for the image will remove an existing image. Although you can change the cruise day for a DailyTheme,
you can't set the day to equal a day that already has a theme record. This means it'll take extra steps if you want to swap days for 2 themes.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 201 Created` if the theme was added successfully.

### `deleteDailyThemeHandler(_:)`

`POST /api/v3/admin/dailytheme/ID/delete`
`DELETE /api/v3/admin/dailytheme/ID/`

``` swift
func deleteDailyThemeHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Deletes a daily theme.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 201 Created` if the theme was added successfully.
