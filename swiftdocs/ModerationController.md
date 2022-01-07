# ModerationController

The collection of `/api/v3/mod/` route endpoints and handler functions related to moderation tasks.

``` swift
struct ModerationController: APIRouteCollection 
```

All routes in this group should be restricted to users with moderation priviliges. This controller returns data of
a privileged nature, including contents of user reports, edit histories of user content, and log data about moderation actions.

Note that some moderation actions aren't in this file. Most such endpoints have a handler method allowing a user
to operate on their own content, but also allowing a mod to operate on other users' content. For example, `twarrtUpdateHandler` lets
a user edit a twarrt they wrote, but also lets mods edit any user's twarrt.

The routes in this controller that return data on various Reportable content types are designed to return everything a Mod might need
to make moderation decisions, all in one call. In many cases that means calls return multiple array types with no paging or array limits.
In non-degenerate cases the arrays should less than ~20 elements. Additionally, there are few moderators and they won't be calling these
methods multiple times per second.

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `reportsHandler(_:)`

`GET /api/v3/mod/reports`

``` swift
func reportsHandler(_ req: Request) throws -> EventLoopFuture<[ReportModerationData]> 
```

Retrieves the full `Report` model of all reports.

#### Throws

403 error if the user is not an admin.

#### Returns

An array of [[Report]] objects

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

#### Parameters

  - reportID: in URL path. Note that this method actually operates on all reports referring to the same content as the indicated report.

#### Throws

403 error if the user is not an admin.

#### Returns

200 OK on success

### `closeReportsHandler(_:)`

`POST /api/v3/mod/reports/ID/closeall`

``` swift
func closeReportsHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Closes all reports filed against the same piece of content as the given report. That is, if there are several user reports
concerning the same post, this will close all of them.

#### Parameters

  - reportID: in URL path. Note that this method actually operates on all reports referring to the same content as the indicated report.

#### Throws

403 error if the user is not an admin.

#### Returns

200 OK on success

### `moderatorActionLogHandler(_:)`

`GET /api/v3/mod/moderationlog`

``` swift
func moderatorActionLogHandler(_ req: Request) throws -> EventLoopFuture<[ModeratorActionLogData]> 
```

Retrieves ModeratorAction records. These records are a log of Mods using their Mod powers. Generally, if an action 1) modifies the database and
2\) requires that the acting user be a mod to perform the action, it will get logged.

> 

**URL Query Parameters:**

  - `?start=INT` - the offset from the anchor to start. Offset only counts twarrts that pass the filters.

  - `?limit=INT` - the maximum number of twarrts to retrieve: 1-200, default is 50

#### Throws

403 error if the user is not an admin.

#### Returns

An array of [[ModeratorActionLogData]] records.

### `twarrtModerationHandler(_:)`

`GET /api/v3/mod/twarrt/ID`

``` swift
func twarrtModerationHandler(_ req: Request) throws -> EventLoopFuture<TwarrtModerationData> 
```

Moderator only. Returns info admins and moderators need to review a twarrt. Works if twarrt has been deleted. Shows
twarrt's quarantine and reviewed states.

The [[TwarrtModerationData]] contains:

  - The current twarrt contents, even if its deleted

  - Previous edits of the twarrt

  - Reports against the twarrt

  - The twarrt's current deletion and moderation status.

#### Parameters

  - twarrtID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[TwarrtModerationData]] containing a bunch of data pertinient to moderating the twarrt.

### `twarrtSetModerationStateHandler(_:)`

`POST /api/v3/mod/twarrt/ID/setstate/STRING`

``` swift
func twarrtSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the twarrt identified by ID to the [[ContentModerationStatus]] in STRING.
Logs the action to the moderator log unless the user owns the twarrt.

#### Parameters

  - twarrtID: in URL path.
  - moderationState: in URL path. Value must match a [[ContentModerationStatus]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `forumPostModerationHandler(_:)`

`GET /api/v3/mod/forumpost/ID`

``` swift
func forumPostModerationHandler(_ req: Request) throws -> EventLoopFuture<ForumPostModerationData> 
```

Moderator only. Returns info admins and moderators need to review a forumPost. Works if forumPost has been deleted. Shows
forumPost's quarantine and reviewed states.

The [[ForumPostModerationData]] contains:

  - The current post contents, even if its deleted

  - Previous edits of the post

  - Reports against the post

  - The post's current deletion and moderation status.

#### Parameters

  - postID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[ForumPostModerationData]] containing a bunch of data pertinient to moderating the post.

### `forumPostSetModerationStateHandler(_:)`

`POST /api/v3/mod/forumpost/ID/setstate/STRING`

``` swift
func forumPostSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the post idententified by ID to the [[ContentModerationStatus]] in STRING.
Logs the action to the moderator log unless the user owns the post.

#### Parameters

  - postID: in URL path.
  - moderationState: in URL path. Value must match a [[ContentModerationStatus]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `forumModerationHandler(_:)`

`GET /api/v3/mod/forum/ID`

``` swift
func forumModerationHandler(_ req: Request) throws -> EventLoopFuture<ForumModerationData> 
```

Moderator only. Returns info admins and moderators need to review a forum. Works if forum has been deleted. Shows
forum's quarantine and reviewed states. Reports against forums should be reserved for reporting problems with the forum's title.
Likely, they'll also get used to report problems with individual posts.

The [[ForumModerationData]] contains:

  - The current forum contents, even if its deleted

  - Previous edits of the forum

  - Reports against the forum

  - The forum's current deletion and moderation status.

#### Parameters

  - forumID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[ForumModerationData]]  containing a bunch of data pertinient to moderating the forum.

### `forumSetModerationStateHandler(_:)`

`POST /api/v3/mod/forum/ID/setstate/STRING`

``` swift
func forumSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the forum idententified by ID to the [[ContentModerationStatus]] in STRING.
Logs the action to the moderator log unless the current user owns the forum.

#### Parameters

  - forumID: in URL path.
  - moderationState: in URL path. Value must match a [[ContentModerationStatus]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `forumSetCategoryHandler(_:)`

\`POST /api/v3/mod/forum/:forum\_ID/setcategory/:category\_ID

``` swift
func forumSetCategoryHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Moves the indicated forum into the indicated category. Logs the action to the moderation log.

### `fezModerationHandler(_:)`

`GET /api/v3/mod/fez/ID`

``` swift
func fezModerationHandler(_ req: Request) throws -> EventLoopFuture<FezModerationData> 
```

Moderator only. Returns info admins and moderators need to review a Fez. Works if fez has been deleted. Shows
fez's quarantine and reviewed states.

The [[FezModerationData]] contains:

  - The current fez contents, even if its deleted

  - Previous edits of the fez

  - Reports against the fez

  - The fez's current deletion and moderation status.

#### Parameters

  - fezID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezModerationData]] containing a bunch of data pertinient to moderating the forum.

### `fezSetModerationStateHandler(_:)`

` POST /api/v3/mod/fez/ID/setstate/STRING`

``` swift
func fezSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the fez identified by ID to the [[ContentModerationStatus]] in STRING.
Logs the action to the moderator log unless the current user owns the fez.

#### Parameters

  - fezID: in URL path.
  - moderationState: in URL path. Value must match a [[ContentModerationStatus]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `fezPostModerationHandler(_:)`

`GET /api/v3/mod/fezpost/:post_id`

``` swift
func fezPostModerationHandler(_ req: Request) throws -> EventLoopFuture<FezPostModerationData> 
```

Moderator only. Returns info admins and moderators need to review a Fez post. Works if post has been deleted. Shows
fez's quarantine and reviewed states.

The [[FezPostModerationData]] contains:

  - The current post contents, even if its deleted

  - Previous edits of the fez post

  - Reports against the post

  - The post's current deletion and moderation status.

#### Parameters

  - fezPostID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezPostModerationData]] containing a bunch of data pertinient to moderating the forum.

### `fezPostSetModerationStateHandler(_:)`

` POST /api/v3/mod/fezpost/:post_id/setstate/STRING`

``` swift
func fezPostSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the fez post identified by ID to the [[ContentModerationStatus]] in STRING.
Logs the action to the moderator log unless the current user authored the post.

#### Parameters

  - fezPostID: in URL path.
  - moderationState: in URL path. Value must match a [[ContentModerationStatus]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `profileModerationHandler(_:)`

` GET /api/v3/mod/profile/ID`

``` swift
func profileModerationHandler(_ req: Request) throws -> EventLoopFuture<ProfileModerationData> 
```

Moderator only. Returns info admins and moderators need to review a User Profile. The returned info pertains to the user's profile and avatar image --
for example, the web site puts the button allowing mods to edit a user's profile fields on this page.

The [[ProfileModerationData]] contains:

  - The user's profile info and avatar

  - Previous edits of the profile and avatar

  - Reports against the user's profile

  - The user's current  moderation status.

#### Parameters

  - userID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[ProfileModerationData]] containing a bunch of data pertinient to moderating the user's profile.

### `profileSetModerationStateHandler(_:)`

` POST /api/v3/mod/profile/ID/setstate/STRING`

``` swift
func profileSetModerationStateHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the moderation state enum on the profile idententified by userID to the [[ContentModerationStatus]] in STRING.
Logs the action to the moderator log unless the moderator is changing state on their own profile..

#### Parameters

  - userID: in URL path.
  - moderationState: in URL path. Value must match a [[ContentModerationStatus]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested moderation status was set.

### `userModerationHandler(_:)`

` GET /api/v3/mod/user/ID`

``` swift
func userModerationHandler(_ req: Request) throws -> EventLoopFuture<UserModerationData> 
```

Moderator only. Returns info admins and moderators need to review a User. User moderation in this context means actions taken against the User account
itself,  such as banning and temp-quarantining. These actions don't edit or remove content but prevent the user from creating any more content.

The [[UserModerationData]] contains:

  - UserHeaders for the User's primary account and any sub-accounts.

  - Reports against content authored by any of the above accounts, for all content types (twarrt, forum posts, profile, user image)

  - The user's current access level.

  - Any temp ban the user has.

#### Parameters

  - userID: in URL path.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[UserModerationData]] containing a bunch of data pertinient to moderating the forum.

### `userSetAccessLevelHandler(_:)`

` POST /api/v3/mod/user/ID/setaccesslevel/STRING`

``` swift
func userSetAccessLevelHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Sets the accessLevel enum on the user idententified by userID to the [[UserAccessLevel]] in STRING.
Moderators (and above) cannot use this method to change the access level of other mods (and above). Nor can they use this to
reduce their own access level to non-moderator status.

This method cannot be used to elevate access level to `moderator` or higher. APIs to do this are in AdminController.

The primary account and all sub-accounts linked to the given User account are affected by the change in access level. The passed-in UserID may
be either a primary or sub-account.

#### Parameters

  - userID: in URL path.
  - accessLevel: in URL path. Value must match a [[UserAccessLevel]] rawValue.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested access level was set.

### `applyUserTempQuarantine(_:)`

` POST /api/v3/mod/user/ID/tempquarantine/INT`

``` swift
func applyUserTempQuarantine(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Moderator only. Applies a tempory quarantine on a user for INT hours, starting immediately. While quarantined, the user may not
create or edit content, but can still read others' content. They can still talk in private Seamail chats.

The primary account and all sub-accounts linked to the given User account are affected by the temporary ban. The passed-in UserID may
be either a primary or sub-account.

#### Parameters

  - userID: in URL path.
  - quarantineHours: in URL path. Must be a integer number.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`HTTPStatus` .ok if the requested quarantine was set.
