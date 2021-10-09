# AdminController

The collection of `/api/v3/admin` route endpoints and handler functions related to admin tasks.

``` swift
struct AdminController: APIRouteCollection 
```

All routes in this group should be restricted to users with administrator priviliges. This controller returns data of
a privledged nature, and has control endpoints for setting overall server state.

## Inheritance

`APIRouteCollection`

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

### `settingsHandler(_:)`

`GET /api/v3/admin/serversettings`

``` swift
func settingsHandler(_ req: Request) throws -> SettingsAdminData 
```

Returns the current state of the server's Settings structure.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`SettingsAdminData`

### `settingsUpdateHandler(_:)`

`POST /api/v3/admin/serversettings/update`

``` swift
func settingsUpdateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Updates a bunch of settings in the Settings.shared object.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 201 Created` if the theme was added successfully.

### `scheduleUploadPostHandler(_:)`

`POST /api/v3/admin/schedule/upload`

``` swift
func scheduleUploadPostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Handles the POST of a new schedule .ics file.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 200 OK`

### `scheduleChangeVerificationHandler(_:)`

`GET /api/v3/admin/schedule/verify`

``` swift
func scheduleChangeVerificationHandler(_ req: Request) throws -> EventLoopFuture<EventUpdateDifferenceData> 
```

Returns a struct showing the differences between the current schedule and the (already uploaded and saved to a local file) new schedule.

Note: This is a separate GET call, instead of the response from POSTing the updated .ics file, so that verifying and applying a schedule
update can be idempotent. Once an update is uploaded, you can call the validate and apply endpoints repeatedly if necessary.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 200 OK`

### `scheduleChangeApplyHandler(_:)`

`POST /api/v3/admin/schedule/update/apply`

``` swift
func scheduleChangeApplyHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Applies schedule changes to the schedule. Reads in a previously uploaded schedule file from `/admin/uploadschedule.ics` and creates,
deletes, and updates Event objects as necessary. If `forumPosts` is `true`, creates posts in Event forums notifying users of the schedule
change. Whether `forumPosts` is true or not, forums are created for new Events, and forum titles and initial posts are updated to match
the updated event info.

URL Query Parameters:

  - `?processDeletes=true` to delete existing events not in the update list. Only set this if the update file is a comprehensive list of all events.

  - `?forumPosts=true` to create posts in the Event Forum of each modified event, alerting readers of the event change. We may want to forego
    change posts if we update the schedule as soon as we board the ship. For events created by this update, we always try to create and associate
    a forum for the event.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 200 OK`

### `uploadSchedulePath()`

``` swift
func uploadSchedulePath() throws -> URL 
```
