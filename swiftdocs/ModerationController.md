# ModerationController

The collection of `/api/v3/mod/*` route endpoints and handler functions related to moderation tasks..

``` swift
struct ModerationController: APIRouteCollection 
```

All routes in this group should be restricted to users with moderation priviliges. This controller returns data of
a privledged nature, including contents of user reports, edit histories of user content, and log data about moderation actions.

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `reportsHandler(_:)`

`GET /api/v3/mod/reports`

``` swift
func reportsHandler(_ req: Request) throws -> EventLoopFuture<[ReportAdminData]> 
```

Retrieves the full `Report` model of all reports.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if the user is not an admin.

#### Returns

`[Report]`.

### `beginProcessingReportsHandler(_:)`

`POST /api/v3/mod/reports/ID/handleall`

``` swift
func beginProcessingReportsHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

This call is how a Moderator can take a user Report off the queue and begin handling it. More correctly, it takes all user reports referring to the same
piece of content and marks them all handled at once.

Moving reports through the 'handling' state is not necessary--you can go straight to 'closed'--but this marks the reports as being 'taken' by the given mod
so other mods can avoid duplicate or conflicting work. Also, any ModeratorActions taken while a mod has reports in the 'handling' state get tagged with an
identifier that matches the actions to the reports. Reports should be closed once a mod is done with them.

### `closeReportsHandler(_:)`

`POST /api/v3/mod/reports/ID/closeall`

``` swift
func closeReportsHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Closes all reports filed against the same piece of content as the given report. That is, if there are several user reports
concerning the same post, this will close all of them.

### `moderatorActionLogHandler(_:)`

`GET /api/v3/mod/moderationlog`

``` swift
func moderatorActionLogHandler(_ req: Request) throws -> EventLoopFuture<[ModeratorActionLogData]> 
```

Retrieves ModeratorAction recoreds. These records are a log of Mods using their Mod powers.

URL Query Parameters:

  - `?start=INT` - the offset from the anchor to start. Offset only counts twarrts that pass the filters.

  - `?limit=INT` - the maximum number of twarrts to retrieve: 1-200, default is 50

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if the user is not an admin.

#### Returns

`[Report]`.

### `twarrtModerationHandler(_:)`

` GET /api/v3/mod/twarrt/ID`

``` swift
func twarrtModerationHandler(_ req: Request) throws -> EventLoopFuture<TwarrtModerationData> 
```

Moderator only. Returns info admins and moderators need to review a twarrt. Works if twarrt has been deleted. Shows
twarrt's quarantine and reviewed states.

The `TwarrtModerationData` contains:

  - The current twarrt contents, even if its deleted

  - Previous edits of the twarrt

  - Reports against the twarrt

  - The twarrt's current deletion and moderation status.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`TwarrtModerationData` containing a bunch of data pertinient to moderating the twarrt.

### `twarrtSetModerationStateHandler(_:)`

` POST /api/v3/mod/twarrt/ID/setstate/STRING`

``` swift
func twarrtSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the twarrt idententified by ID to the `ModerationState` in STRING.
Logs the action to the moderator log unless the user owns the twarrt.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `forumPostModerationHandler(_:)`

` GET /api/v3/mod/forumpost/ID`

``` swift
func forumPostModerationHandler(_ req: Request) throws -> EventLoopFuture<ForumPostModerationData> 
```

Moderator only. Returns info admins and moderators need to review a forumPost. Works if forumPost has been deleted. Shows
forumPost's quarantine and reviewed states.

The `ForumPostModerationData` contains:

  - The current post contents, even if its deleted

  - Previous edits of the post

  - Reports against the post

  - The post's current deletion and moderation status.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`ForumPostModerationData` containing a bunch of data pertinient to moderating the post.

### `forumPostSetModerationStateHandler(_:)`

` POST /api/v3/mod/forumpost/ID/setstate/STRING`

``` swift
func forumPostSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the post idententified by ID to the `ModerationState` in STRING.
Logs the action to the moderator log unless the user owns the post.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `forumModerationHandler(_:)`

` GET /api/v3/mod/forum/ID`

``` swift
func forumModerationHandler(_ req: Request) throws -> EventLoopFuture<ForumModerationData> 
```

Moderator only. Returns info admins and moderators need to review a forum. Works if forum has been deleted. Shows
forum's quarantine and reviewed states. Reports against forums should be reserved for reporting problems with the forum's title.
Likely, they'll also get used to report problems with individual posts.

The `ForumModerationData` contains:

  - The current forum contents, even if its deleted

  - Previous edits of the forum

  - Reports against the forum

  - The forum's current deletion and moderation status.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`ForumModerationData` containing a bunch of data pertinient to moderating the forum.

### `forumSetModerationStateHandler(_:)`

` POST /api/v3/mod/forum/ID/setstate/STRING`

``` swift
func forumSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the forum idententified by ID to the `ModerationState` in STRING.
Logs the action to the moderator log unless the current user owns the forum.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `fezModerationHandler(_:)`

` GET /api/v3/mod/fez/ID`

``` swift
func fezModerationHandler(_ req: Request) throws -> EventLoopFuture<FezModerationData> 
```

Moderator only. Returns info admins and moderators need to review a Fez. Works if fez has been deleted. Shows
fez's quarantine and reviewed states.

The `FezModerationData` contains:

  - The current fez contents, even if its deleted

  - Previous edits of the fez

  - Reports against the fez

  - The fez's current deletion and moderation status.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`FezModerationData` containing a bunch of data pertinient to moderating the forum.

### `fezSetModerationStateHandler(_:)`

` POST /api/v3/mod/fez/ID/setstate/STRING`

``` swift
func fezSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the fez idententified by ID to the `ModerationState` in STRING.
Logs the action to the moderator log unless the current user owns the fez.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.
