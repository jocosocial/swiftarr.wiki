# FezController

The collection of /api/v3/fez/\* route endpoints and handler functions related
to FriendlyFez/LFG barrels.

``` swift
struct FezController: APIRouteCollection 
```

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `typesHandler(_:)`

`/GET /api/v3/fez/types`

``` swift
func typesHandler(_ req: Request) throws -> [String] 
```

Retrieve a list of all values for `FezType` as strings.

#### Returns

An array of `String` containing the `.label` value for each type.

### `openHandler(_:)`

`GET /api/v3/fez/open`

``` swift
func openHandler(_ req: Request) throws -> EventLoopFuture<FezListData> 
```

Retrieve FriendlyFezzes with open slots and a startTime of no earlier than one hour ago. Results are returned sorted by start time, then by title.

**URL Query Parameters:**

  - `?cruiseday=INT` - Only return fezzes occuring on this day of the cruise. Embarkation Day is day 0.

  - `?type=STRING` - Only return fezzes of this type, there STRING is a `FezType.fromAPIString()` string.

  - `?start=INT` - The offset to the first result to return in the filtered + sorted array of results.

  - `?limit=INT` - The maximum number of fezzes to return; defaults to 50.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

An array of [[FezData]] containing current fezzes with open slots.

### `joinedHandler(_:)`

`GET /api/v3/fez/joined`

``` swift
func joinedHandler(_ req: Request) throws -> EventLoopFuture<FezListData> 
```

Retrieve all the FriendlyFez chats that the user has joined. Results are sorted by descending fez update time.

**Query Parameters:**

  - `?type=STRING` -&#9;Only return fezzes of the given fezType. See `FezType` for a list.

  - `?excludetype=STRING` - Don't return fezzes of the given type. See `FezType` for a list.

  - `?start=INT` - The offset to the first result to return in the filtered + sorted array of results.

  - `?limit=INT` - The maximum number of fezzes to return; defaults to 50.

Moderators and above can use the `foruser` query parameter to access pseudo-accounts:

  - `?foruser=NAME` - Access the "moderator" or "twitarrteam" seamail accounts.

`/GET /api/v3/fez/types` is  the canonical way to get the list of acceptable values. Type and excludetype are exclusive options, obv.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

An array of [[FezData]] containing all the fezzes joined by the user.

### `ownerHandler(_:)`

`GET /api/v3/fez/owner`

``` swift
func ownerHandler(_ req: Request) throws -> EventLoopFuture<FezListData> 
```

Retrieve the FriendlyFez barrels created by the user.

> 

**Query Parameters:**

  - `?type=STRING` -&#9;Only return fezzes of the given fezType. See `FezType` for a list.

  - `?excludetype=STRING` - Don't return fezzes of the given type. See `FezType` for a list.

  - `?start=INT` - The offset to the first result to return in the filtered + sorted array of results.

  - `?limit=INT` - The maximum number of fezzes to return; defaults to 50.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

An array of [[FezData]] containing all the fezzes created by the user.

### `fezHandler(_:)`

`GET /api/v3/fez/ID`

``` swift
func fezHandler(_ req: Request) throws -> EventLoopFuture<FezData> 
```

Retrieve information about the specified FriendlyFez. For users that aren't members of the fez, this info will be the same as
the info returned for `openHandler`. For users that have joined the fez the `FezData.MembersOnlyData` will be populated, as will
the `FezPost`s.

**Query Parameters:**

  - `?start=INT` - The offset to the first result to return in the filtered + sorted array of results.

  - `?limit=INT` - The maximum number of fezzes to return; defaults to 50.

Start and limit only have an effect when the user is a member of the Fez. Limit defaults to 50 and start defaults to `(readCount / limit) * limit`,
where readCount is how many posts the user has read already.

Moderators and above can use the `foruser` query parameter to access pseudo-accounts:

  - `?foruser=NAME` - Access the "moderator" or "twitarrteam" seamail accounts.

When a member calls this method, it updates the member's `readCount`, marking all posts read up to `start + limit`.
However, the returned readCount is the value before updating. If there's 5 posts in the chat, and the member has read 3 of them, the returned
`FezData` has 5 posts, we return 3 in `FezData.readCount`field, and update the pivot's readCount to 5.

`FezPost`s are ordered by creation time.

> 

#### Parameters

  - fezID: in the URL path.

#### Throws

404 error if a block between the user and fez owner applies. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] with fez info and all discussion posts.

### `joinHandler(_:)`

`POST /api/v3/fez/ID/join`

``` swift
func joinHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Add the current user to the FriendlyFez. If the `.maxCapacity` of the fez has been
reached, the user is added to the waiting list.

> 

#### Parameters

  - fezID: in the URL path.

#### Throws

400 error if the supplied ID is not a fez barrel or user is already in fez. 404 error if a block between the user and fez owner applies. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] containing the updated fez data.

### `unjoinHandler(_:)`

`POST /api/v3/fez/ID/unjoin`

``` swift
func unjoinHandler(_ req: Request) throws -> EventLoopFuture<FezData> 
```

Remove the current user from the FriendlyFez. If the `.maxCapacity` of the fez had
previously been reached, the first user from the waiting list, if any, is moved to the
participant list.

#### Parameters

  - fezID: in the URL path.

#### Throws

400 error if the supplied ID is not a fez barrel. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] containing the updated fez data.

### `postAddHandler(_:)`

`POST /api/v3/fez/ID/post`

``` swift
func postAddHandler(_ req: Request) throws -> EventLoopFuture<FezPostData> 
```

Add a `FezPost` to the specified `FriendlyFez`.

Open fez types are only permitted to have 1 image per post. Private fezzes (aka Seamail) cannot have any images.

#### Parameters

  - fezID: in URL path
  - requestBody: [[PostContentData]]

#### Throws

404 error if the fez is not available. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezPostData]] containing the user's new post.

### `postDeleteHandler(_:)`

`POST /api/v3/fez/post/ID/delete`
`DELETE /api/v3/fez/post/ID`

``` swift
func postDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Delete a `FezPost`. Must be author of post.

#### Parameters

  - fezID: in URL path

#### Throws

403 error if user is not the post author. 404 error if the fez is not available. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

HTTP 204 No Content

### `reportFezPostHandler(_:)`

`POST /api/v3/fez/post/ID/report`

``` swift
func reportFezPostHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Creates a `Report` regarding the specified `FezPost`.

> 

#### Parameters

  - postID: in URL path, the ID of the post being reported.
  - requestBody: [[ReportData]] payload in the HTTP body.

#### Returns

201 Created on success.

### `createHandler(_:)`

`POST /api/v3/fez/create`

``` swift
func createHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Create a `FriendlyFez`. The creating user is automatically added to the participant list.

The list of recognized values for use in the `.fezType` field is obtained from
`GET /api/v3/fez/types`.

The `startTime`, `endTime`, and `location` fields are optional. Pass nil for these fields if the
values are unknown/not applicable. Clients should convert nils in these fields to "TBD" for display.

> 

A value of 0 in either the `.minCapacity` or `.maxCapacity` fields indicates an undefined
limit: "there is no minimum", "there is no maximum".

#### Parameters

  - requestBody: [[FezContentData]] payload in the HTTP body.

#### Throws

400 error if the supplied data does not validate.

#### Returns

[[FezData]] containing the newly created fez.

### `cancelHandler(_:)`

`POST /api/v3/fez/ID/cancel`

``` swift
func cancelHandler(_ req: Request) throws -> EventLoopFuture<FezData> 
```

Cancel a FriendlyFez. Owner only. Cancelling a Fez is different from deleting it. A canceled fez is still visible; members may still post to it.
But, a cenceled fez does not show up in searches for open fezzes, and should be clearly marked in UI to indicate that it's been canceled.

> 

#### Parameters

  - fezID: in URL path.

#### Throws

403 error if user is not the fez owner. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] with the updated fez info.

### `fezDeleteHandler(_:)`

`POST /api/v3/fez/ID/delete`
`DELETE /api/v3/fez/ID`

``` swift
func fezDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Delete the specified `FriendlyFez`. This soft-deletes the fez. Posts are left as-is.

To delete, the user must have an access level allowing them to delete the fez. Currently this means moderators and above.
The owner of a fez may Cancel the fez, which tells the members the fez was cancelled, but does not delete it.

#### Parameters

  - fezID: in URL path.

#### Throws

403 error if the user is not permitted to delete.

#### Returns

204 No Content on success.

### `updateHandler(_:)`

`POST /api/v3/fez/ID/update`

``` swift
func updateHandler(_ req: Request) throws -> EventLoopFuture<FezData> 
```

Update the specified FriendlyFez with the supplied data. Updating a cancelled fez will un-cancel it.

> 

#### Parameters

  - fezID: in URL path.
  - requestBody: [[FezContentData]] payload in the HTTP body.

#### Throws

400 error if the data is not valid. 403 error if user is not fez owner. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] containing the updated fez info.

### `userAddHandler(_:)`

`POST /api/v3/fez/ID/user/ID/add`

``` swift
func userAddHandler(_ req: Request) throws -> EventLoopFuture<FezData> 
```

Add the specified `User` to the specified FriendlyFez barrel. This lets a fez owner invite others.

#### Parameters

  - fezID: in URL path.
  - userID: in URL path.

#### Throws

400 error if user is already in barrel. 403 error if requester is not fez owner. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] containing the updated fez info.

### `userRemoveHandler(_:)`

`POST /api/v3/fez/ID/user/:userID/remove`

``` swift
func userRemoveHandler(_ req: Request) throws -> EventLoopFuture<FezData> 
```

Remove the specified `User` from the specified FriendlyFez barrel. This lets a fez owner remove others.

#### Parameters

  - fezID: in URL path.
  - userID: in URL path.

#### Throws

400 error if user is not in the barrel. 403 error if requester is not fez owner. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

[[FezData]] containing the updated fez info.

### `reportFezHandler(_:)`

`POST /api/v3/fez/ID/report`

``` swift
func reportFezHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Creates a `Report` regarding the specified `Fez`. This reports on the Fez itself, not any of its posts in particular. This could mean a
Fez with reportable content in its Title, Info, or Location fields, or a bunch of reportable posts in the fez.

> 

#### Parameters

  - fezID: in URL path, the Fez ID to report.
  - requestBody: [[ReportData]]

#### Returns

201 Created on success.

### `createFezSocket(_:_:)`

`WS /api/v3/fez/:fezID/socket`

``` swift
func createFezSocket(_ req: Request, _ ws: WebSocket) 
```

Opens a websocket to receive updates on the given fez. At the moment there's only 2 messages that the client may receive:

  - [[SocketFezPostData]] - sent when a post is added to the fez.

  - [[SocketMemberChangeData]] - sent when a member joins/leaves the fez.

Note that there's a bunch of other state change that can happen with a fez; I haven't built out code to send socket updates for them.
The socket returned by this call is only intended for receiving updates; there are no client-initiated messages defined for this socket.
Posting messages, leaving the fez, updating or canceling the fez and any other state changes should be performed using the various
POST methods of this controller.

The server validates membership before sending out each socket message, but be sure to close the socket if the user leaves the fez.
This method is designed to provide updates only while a user is viewing the fez in your app--don't open one of these sockets for each
fez a user joins and keep them open continually. Use `WS /api/v3/notification/socket` for long-term status updates.

### `forwardPostToSockets(_:_:on:)`

``` swift
func forwardPostToSockets(_ fez: FriendlyFez, _ post: FezPost, on req: Request) throws 
```

### `forwardMembershipChangeToSockets(_:participantID:joined:on:)`

``` swift
func forwardMembershipChangeToSockets(_ fez: FriendlyFez, participantID: UUID, joined: Bool, on req: Request) throws 
```

### `buildFezData(from:with:posts:for:on:)`

``` swift
func buildFezData(from fez: FriendlyFez, with pivot: FezParticipant? = nil, posts: [FezPostData]? = nil, 
			for cacheUser: UserCacheData, on req: Request) throws -> FezData 
```

### `buildPostsForFez(_:pivot:on:user:)`

``` swift
func buildPostsForFez(_ fez: FriendlyFez, pivot: FezParticipant?, on req: Request, user: UserCacheData) throws
			-> EventLoopFuture<([FezPostData], Paginator)> 
```

### `getUserPivot(fez:userID:on:)`

``` swift
func getUserPivot(fez: FriendlyFez, userID: UUID, on db: Database) -> EventLoopFuture<FezParticipant?> 
```

### `userCanViewMemberData(user:fez:)`

``` swift
func userCanViewMemberData(user: UserCacheData, fez: FriendlyFez) -> Bool 
```

### `getEffectiveUser(user:req:)`

``` swift
func getEffectiveUser(user: UserCacheData, req: Request) throws -> UserCacheData 
```
