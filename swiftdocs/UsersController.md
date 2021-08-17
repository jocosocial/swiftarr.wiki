# UsersController

The collection of `/api/v3/user/*` route endpoints and handler functions related
to a user's own data.

``` swift
struct UsersController: APIRouteCollection 
```

Separating these from the endpoints related to users in general helps make for a
cleaner collection, since use of `User.parameter` in the paths here can be avoided
entirely.

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `findHandler(_:)`

`GET /api/v3/users/find/STRING`

``` swift
func findHandler(_ req: Request) throws -> UserHeader 
```

Retrieves a user's `UserHeader` using either an ID (UUID string) or a username.

This endpoint is of limited utility, but is included for the case of obtaining a
user's ID from a username. If you have an ID and want the associated username, use
the more efficient `/api/v3/users/ID` endpoint instead.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

404 error if no match is found.

#### Returns

`UserHeader` containing the user's ID, username and timestamp of last profile update.

### `headerHandler(_:)`

`GET /api/v3/users/ID`

``` swift
func headerHandler(_ req: Request) throws -> UserHeader 
```

Retrieves the specified user's `UserHeader` info.

This endpoint provides one-off retrieval of the user information appropriate for
a header on posted content – the user's ID, current generated `.displayedName`, and
filename of their current profile image.

For bulk data retrieval, see the `ClientController` endpoints.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`UserHeader` containing the user's ID, `.displayedName` and profile image filename.

### `profileHandler(_:)`

`GET /api/v3/users/ID/profile`

``` swift
func profileHandler(_ req: Request) throws -> EventLoopFuture<ProfilePublicData> 
```

Retrieves the specified user's profile, as a `ProfilePublicData` object.

This endpoint can be reached with either Basic or Bearer authenticaton. If using Basic
(requesting user is *not* logged in), the data returned may be a limited subset if the
profile user's `.limitAccess` setting is `true`, and the `.message` field will contain
text to inform the viewing user of that fact.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

404 error if the profile is not available. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`ProfilePublicData` containing the displayable properties of the specified user's profile.

### `blockHandler(_:)`

`POST /api/v3/users/ID/block`

``` swift
func blockHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Blocks the specified `User`. The blocking user and any sub-accounts will not be able
to see posts from the blocked `User` or any of their associated sub-accounts, and vice
versa. This affects all forms of communication, public and private, as well as user
searches.

Only the specified user is added to the block list, so as not to explicitly expose the
ownership of any other accounts the blocked user may be using. The blocking of any
associated user accounts is handled under the hood.

Users with an `.accessLevel` of `.moderator` or higher may not be blocked. A block
applied to such accounts will be accepted, but is effectively a uni-directional block.
That is, the blocking user will not see the blocked user, but the blocked privileged
user will still see the blocking user throughout the public areas of the system, and
their role accounts will still be visible to the blocking user.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

201 Created on success.

### `matchAllNamesHandler(_:)`

`GET /api/v3/users/match/allnames/STRING`

``` swift
func matchAllNamesHandler(_ req: Request) throws -> EventLoopFuture<[UserHeader]> 
```

Retrieves all `User.userSearch` values containing the specified substring,
returning an array of `UserHeader` structs..
The intended use for this endpoint is to help isolate a particular user in an
auto-complete type scenario, by searching **all** of the `.displayName`, `.username`
and `.realName` profile fields.

Compare to `/api/v3/user/match/username/STRING`, which searches just `.username` and
returns an array of just strings.

> 

For bulk `.userSearch` data retrieval, see the `ClientController` endpoints.

#### Parameters

  - req: he incoming request `Container`, provided automatically.

#### Throws

403 error if the search term is not permitted.

#### Returns

`[UserHeader]` values of all matching users.

### `matchUsernameHandler(_:)`

`GET /api/v3/users/match/username/STRING`

``` swift
func matchUsernameHandler(_ req: Request) throws -> EventLoopFuture<[String]> 
```

Retrieves all usernames containing the specified substring, returning an array
of `@username` strings. The intended use for this endpoint is to help isolate a
particular user in an auto-complete type scenario.

> 

#### Parameters

  - req: he incoming request `Container`, provided automatically.

#### Returns

`[String]` containng all matching usernames as "@username" strings.

### `muteHandler(_:)`

`POST /api/v3/users/ID/mute`

``` swift
func muteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Mutes the specified `User` for the current user. The muting user will not see public
posts from the muted user. A mute does not affect what is or is not visible to the
muted user. A mute does not affect private communication channels.

A mute does not mute any associated sub-accounts of the muted `User`, nor is it applied
to any of the muting user's associated accounts. It is very much just *this* currently
logged-in username muting *that* one username.

Any user can be muted, including users with privileged `.accessLevel`. Such users are
*not* muted, however, when posting from role accounts. That is, a `.moderator` can post
*as* `@moderator` and it is visible to all users, period.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

201 Created on success.

### `noteCreateHandler(_:)`

`POST /api/v3/users/ID/note`

``` swift
func noteCreateHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Saves a `UserNote` associated with the specified user and the current user.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `NoteCreateData` struct containing the text of the note.

#### Throws

400 error if the profile is a banned user's. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`NoteData` containing the newly created note.

### `noteDeleteHandler(_:)`

`POST /api/v3/users/ID/note/delete`
`DELETE /api/v3/users/ID/note`

``` swift
func noteDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Deletes an existing `UserNote` associated with the specified user's profile and
the current user.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if there is no existing note on the profile. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

204 No Content on success.

### `noteHandler(_:)`

`GET /api/v3/users/ID/note`

``` swift
func noteHandler(_ req: Request) throws -> EventLoopFuture<NoteData> 
```

Retrieves an existing `UserNote` associated with the specified user's profile and
the current user.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if there is no existing note on the profile. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`NoteEditData` containing the note's ID and text.

### `reportHandler(_:)`

`POST /api/v3/users/ID/report`

``` swift
func reportHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Creates a `Report` regarding the specified `User`.

> 

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `ReportData` containing an optional accompanying message.

#### Returns

201 Created on success.

### `unblockHandler(_:)`

`POST /api/v3/users/ID/unblock`

``` swift
func unblockHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Removes a block of the specified `User` and all sub-accounts by the current user and
all associated accounts.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the specified user was not currently blocked. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

204 No Content on success.

### `unmuteHandler(_:)`

`POST /api/v3/users/ID/unmute`

``` swift
func unmuteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Removes a mute of the specified `User` by the current user.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the specified user was not currently muted. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

204 No Content on success.

### `removeBlockFromCache(by:of:on:)`

Updates the cache values for all accounts involved in a block removal. The currently
blocked user and any associated accounts are removed from all blocking user's associated
accounts' blocks caches, and vice versa.

``` swift
func removeBlockFromCache(by requester: User, of user: User, on req: Request) throws -> EventLoopFuture<Void> 
```

To avoid the potential race condition of multiple blocks being modified simultaneously,
a simple locking scheme is used for the removal processing. A lock expires after 1
second if not explicitly deleted. To avoid resulting potential request fulfillment
blocking, `swiftarr` uses an intermediary to perform the block removals, then updates the
atomic keyedCache used for filtering.

#### Parameters

  - requester: The `User` removing the block.
  - user: The `User` currently being blocked.
  - req: The incoming `Request`, which provides the `EventLoop` on which this must run.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

Void.

### `setBlocksCache(by:of:on:)`

Updates the cache values for all accounts involved in a block. Blocked user and any
associated accounts are added to all blocking user's associated accounts' blocks caches,
and vice versa.

``` swift
func setBlocksCache(by requester: User, of user: User, on req: Request) throws -> EventLoopFuture<Void> 
```

To avoid the potential race condition of multiple blocks being modified simultaneously,
a simple locking scheme is used for the block generation. A lock expires after 1 second
if not explicitly deleted. To avoid resulting potential request fulfillment blocking,
`swiftarr` uses an intermediary to perform the block additions, then updates the atomic
keyedCache used for filtering.

#### Parameters

  - requester: The `User` requesting the block.
  - user: The `User` being blocked.
  - req: The incoming `Request`, which provides the `EventLoop` on which this must run.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

Void.
