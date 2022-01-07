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

  - requestBody: [[DailyThemeUploadData]]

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

  - dailyThemeID: in URL path
  - requestBody: [[DailyThemeUploadData]]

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

  - dailyThemeID: in URL path

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 204 noContent` if the theme was deleted successfully.

### `settingsHandler(_:)`

`GET /api/v3/admin/serversettings`

``` swift
func settingsHandler(_ req: Request) throws -> SettingsAdminData 
```

Returns the current state of the server's Settings structure.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[SettingsAdminData]]

### `settingsUpdateHandler(_:)`

`POST /api/v3/admin/serversettings/update`

``` swift
func settingsUpdateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Updates a bunch of settings in the Settings.shared object.

#### Parameters

  - requestBody: [[SettingsUpdateData]]

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 200 OK` if the settings were updated.

### `scheduleUploadPostHandler(_:)`

`POST /api/v3/admin/schedule/update`

``` swift
func scheduleUploadPostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Handles the POST of a new schedule .ics file.

> 

#### Parameters

  - requestBody: [[EventsUpdateData]] which is really one big String (the .ics file) wrapped in JSON.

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

> 

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[EventUpdateDifferenceData]]

### `scheduleChangeApplyHandler(_:)`

`POST /api/v3/admin/schedule/update/apply`

``` swift
func scheduleChangeApplyHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Applies schedule changes to the schedule. Reads in a previously uploaded schedule file from `/admin/uploadschedule.ics` and creates,
deletes, and updates Event objects as necessary. If `forumPosts` is `true`, creates posts in Event forums notifying users of the schedule
change. Whether `forumPosts` is true or not, forums are created for new Events, and forum titles and initial posts are updated to match
the updated event info.

**URL Query Parameters:**

  - `?processDeletes=true` to delete existing events not in the update list. Only set this if the update file is a comprehensive list of all events.

  - `?forumPosts=true` to create posts in the Event Forum of each modified event, alerting readers of the event change. We may want to forego
    change posts if we update the schedule as soon as we board the ship. For events created by this update, we always try to create and associate
    a forum for the event.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTP 200 OK`

### `regCodeStatsHandler(_:)`

`GET /api/v3/admin/regcodes/stats`

``` swift
func regCodeStatsHandler(_ req: Request) throws -> EventLoopFuture<RegistrationCodeStatsData> 
```

Returns basic info about how many regcodes have been used to create accounts, and how many there are in total.
In the future, we may add a capability for admins to create and issue replacement codes to users (or pull codes from a pre-allocated
'replacement' list, or something). This returns stats on those theoretical codes too, but the numbers are all 0.

#### Returns

[[RegistrationCodeStatsData]]

### `userForRegCodeHandler(_:)`

`GET /api/v3/admin/regcodes/find/:search_string`

``` swift
func userForRegCodeHandler(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Checks whether a user has been associated with a registration code. Can also be used to check whether a reg code is valid.
Throws when the reg code is not found primarily to help differentiate between "No reg code found" "No User Found" and "User Found" cases.

#### Throws

400 Bad Request if the reg code isn't found in the db or if it's malformed. We don't check too thoroughly whether it's well-formed.

#### Returns

\[\] if no user has created an account using this reg code yet. If they have, returns a one-item array containing the UserHead of that user.

### `getModeratorsHandler(_:)`

`GET /api/v3/admin/moderators`

``` swift
func getModeratorsHandler(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Returns a list of all site moderators. Only THO and above may call this method.

#### Returns

Array of [[UserHeader]].

### `makeModeratorHandler(_:)`

`POST /api/v3/admin/moderator/promote/:user_id`

``` swift
func makeModeratorHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Makes the target user a moderator. Only admins may call this method. The user must have an access level of `.verified` and not
be temp-quarantined. Unlike the Moderator method that sets access levels, mod promotion only affects the requested account, not
other sub-accounts held by the same user.

#### Throws

badRequest if the target user isn't verified, or if they're temp quarantined.

#### Returns

200 OK if the user was made a mod.

### `demoteToVerifiedHandler(_:)`

`POST /api/v3/admin/user/demote/:user_id`

``` swift
func demoteToVerifiedHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Sets the target user's accessLevel to `.verified` if it was `.moderator`, `.twitarrteam`, or `.tho`.
Must be THO or higher to call any of these; must be admin to demote THO users.

#### Throws

badRequest if the target user isn't a mod.

#### Returns

200 OK if the user was demoted successfully.

### `getTwitarrTeamHandler(_:)`

`GET /api/v3/admin/twitarrteam`

``` swift
func getTwitarrTeamHandler(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Returns a list of all TwitarrTeam members. Only THO and above may call this method.

#### Returns

Array of [[UserHeader]].

### `makeTwitarrTeamHandler(_:)`

`POST /api/v3/admin/twitarrteam/promote/:user_id`

``` swift
func makeTwitarrTeamHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Makes the target user a member of TwitarrTeam. Only admins may call this method. The user must have an access level of `.verified` and not
be temp-quarantined.

#### Throws

badRequest if the target user isn't verified, or if they're temp quarantined.

#### Returns

200 OK if the user was made a mod.

### `getTHOHandler(_:)`

`GET /api/v3/admin/tho`

``` swift
func getTHOHandler(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Returns a list of all users with THO access level. Only THO and Admin may call this method.

THO access level lets users promote other users to Modaerator and TwitarrTeam access, and demote to Banned status. THO users can also post notifications
and set daily themes.

#### Returns

Array of [[UserHeader]].

### `makeTHOHandler(_:)`

`POST /api/v3/admin/tho/promote/:user_id`

``` swift
func makeTHOHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Makes the target user a member of THO (The Home Office). Only admins may call this method. The user must have an access level of `.verified` and not
be temp-quarantined.

#### Throws

badRequest if the target user isn't verified, or if they're temp quarantined.

#### Returns

200 OK if the user was made a mod.

### `getKaraokeManagers(_:)`

`GET /api/v3/admin/karaoke/managers`

``` swift
func getKaraokeManagers(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Returns a list of all Karaoke managers. Karaoke managers are able to create KaraokePlayedSong entries which contain the song that was
performed, who performed it, and the time of the performance.

#### Returns

Array of [[UserHeader]].

### `makeKaraokeManager(_:)`

`POST /api/v3/admin/karaoke/manager/promote/:user_id`

``` swift
func makeKaraokeManager(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Makes the target user a karaoke manager. Only THO and above may call this method. The user being promotedmust have an access level
of `.verified` and not be temp-quarantined. Karaoke Manager status is orthogonal to a user's access level.

#### Throws

badRequest if the target user isn't verified, they're temp quarantined, or already a karaoke manager.

#### Returns

200 OK if the user was made a karaoke manager.

### `removeKaraokeManager(_:)`

`POST /api/v3/admin/karaoke/manager/demote/:user_id`

``` swift
func removeKaraokeManager(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Removes the target user from the list of Karaoke Managers. Only admins may call this method.

#### Throws

badRequest if the target user isn't a Karaoke Manager.

#### Returns

200 OK if the user was demoted successfully.

### `uploadSchedulePath()`

``` swift
func uploadSchedulePath() throws -> URL 
```
