# AlertController

The collection of alert endpoints, with routes for:​
\- getting server time,,
\- getting public address-style announcements,,
\- getting notifications on alertwords,
\- getting notificaitons on incoming Fez messages.

``` swift
struct AlertController: APIRouteCollection 
```

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `globalNotificationHandler(_:)`

`GET /api/v3/notification/global`
`GET /api/v3/notification/user`

``` swift
func globalNotificationHandler(_ req: Request) throws -> EventLoopFuture<UserNotificationData> 
```

Retrieve info on the number of each type of notification supported by Swiftarr.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[​UserNotificationData]]

### `createAnnouncement(_:)`

`POST /api/v3/announcement/create`

``` swift
func createAnnouncement(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Create a new announcement. Requires THO access and above. When a new announcement is created the notification endpoints will start
indicating the new announcement to all users.

#### Parameters

  - requestBody: [[AnnouncementCreateData]]

#### Returns

`HTTPStatus` 201 on success.

### `getAnnouncements(_:)`

`GET /api/v3/notification/announcements`

``` swift
func getAnnouncements(_ req: Request) throws -> EventLoopFuture<[AnnouncementData]> 
```

Returns all active announcements, sorted by creation time, by default.

**URL Query Parameters**

  - `?inactives=true` Also return expired and deleted announcements. THO and admins only.

The purpose if the inactives flag is to allow for finding an expired announcement and re-activating it by changing its expire time. Remember that doing so
doesn't re-alert users who have already read it.

#### Throws

403 error if the user is not permitted to delete.

#### Returns

Array of [[​AnnouncementData]]

### `getSingleAnnouncement(_:)`

`GET /api/v3/notification/announcement/ID`

``` swift
func getSingleAnnouncement(_ req: Request) throws -> EventLoopFuture<AnnouncementData> 
```

Returns a single announcement, identified by its ID. THO and admins only. .

#### Parameters

  - announcementID: The announcement to find

#### Throws

403 error if the user doesn't have THO-level access. 404 if no announcement with the given ID is found.

#### Returns

[[​AnnouncementData]]

### `editAnnouncement(_:)`

`POST /api/v3/notification/announcement/ID/edit`

``` swift
func editAnnouncement(_ req: Request) throws -> EventLoopFuture<AnnouncementData> 
```

Edits an existing announcement. Editing a deleted announcement will un-delete it. Editing an announcement does not change any user's notification status for that
announcement: if a user has seen the announcement already, editing it will not cause the user to be notified that they should read it again.

#### Parameters

  - announcementID: The announcement to edit. Must exist.
  - requestBody: [[AnnouncementCreateData]]

#### Throws

403 error if the user is not permitted to delete.

#### Returns

The updated [[​AnnouncementCreateData]]

### `deleteAnnouncement(_:)`

`POST /api/v3/notification/announcement/ID/delete`
`DELETE /api/v3/notification/announcement/ID`

``` swift
func deleteAnnouncement(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Edits an existing announcement. Editing a deleted announcement will un-delete it. Editing an announcement does not change any user's notification status for that
announcement: if a user has seen the announcement already, editing it will not cause the user to be notified that they should read it again.

#### Parameters

  - announcementIDParam: The announcement to delete.

#### Throws

403 error if the user is not permitted to delete.

#### Returns

204 NoContent on success.

### `getDailyThemes(_:)`

`GET /api/v3/notification/dailythemes`

``` swift
func getDailyThemes(_ req: Request) throws -> EventLoopFuture<[DailyThemeData]> 
```

Returns information about all the daily themes currently registered.

#### Throws

403 error if the user is not permitted to delete.

#### Returns

An array of [[​DailyThemeData]] on success.
