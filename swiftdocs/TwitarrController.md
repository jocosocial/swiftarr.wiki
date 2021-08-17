# TwitarrController

The collection of `/api/v3/twitarr/*` route endpoint and handler functions related
to the twit-arr stream.

``` swift
struct TwitarrController: APIRouteCollection 
```

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Methods

### `registerRoutes(_:)`

Required. Resisters routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `twarrtHandler(_:)`

`GET /api/v3/twitarr/ID`

``` swift
func twarrtHandler(_ req: Request) throws -> EventLoopFuture<TwarrtDetailData> 
```

Retrieve the specfied `Twarrt` with full user `LikeType` data.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

404 error if the twarrt is not available.

#### Returns

`TwarrtDetaildata` containing the specified twarrt.

### `twarrtsHandler(_:)`

`GET /api/v3/twitarr`

``` swift
func twarrtsHandler(_ req: Request) throws -> EventLoopFuture<[TwarrtData]> 
```

Retrieve an array of `Twarrt`s. This query supports several optional query parameters.

Parameters that filter the set of returned `Twarrt`s. These may be combined (but only one instance of each);
the result set will match all provided filters.

  - `?search=STRING` - Only return twarrts whose text contains the search string.

  - `?hashtag=STRING` - Only return twarrts whose text contains the given \#hashtag. The \# is not required in the  value.

  - `?mentions=STRING` - Only return twarrts that @mention the given username. The @ is not required in the value.

  - `?byuser=ID` - Only return twarrts authored by the given user.

  - `?inbarrel=ID` - Only return twarrts authored by any user in the given `.seamonkey` type `Barrel`.

Parameters that set the anchor. The anchor can be a specific `Twarrt`, a `Date`, or the first or last twarrt in the stream.
These parameters are mutually exclusive. The default anchor if none is specified is `?from=last`.
If you specify a twarrt ID as an anchor, that twarrt does not need to pass the filter params (see above).

  - `?after=ID` - the ID of the twarrt *after* which the retrieval should start (newer).

  - `?before=ID` - the ID of the twarrt *before* which the retrieval should start (older).

  - `?afterdate=DATE` - the timestamp *after* which the retrieval should start (newer).

  - `?beforedate=DATE` - the timestamp *before* which the retrieval should start (older).

  - `?from=STRING` - retrieve starting from "first" or "last".

These parameters operate on the filtered set of twarrts, starting at the anchor, above. These parameters can be used
to implement paging that is invariant to new results being added while displaying filtered twarrts. That is, for an initial call
with `?hashtag=joco&from=last`, on subsequent calls you can call `?hashtag=joco&before=<id of first result>&start=50`
and you will get the 50 twarrts containing the \#joco hashtag, occuring immediately before the 50 results returned in the first call--
even if there have been more twarrts posted with the hashtag in the interim.

  - `?start=INT` - the offset from the anchor to start. Offset only counts twarrts that pass the filters.

  - `?limit=INT` - the maximum number of twarrts to retrieve: 1-200, default is 50

A query without additional parameters defaults to `?limit=50&from=last`, the 50 most
recent twarrts.

`DATE` values can be either `TimeInterval` values (Doubles) since epoch, or ISO8601
string representations including milliseconds ("yyyy-MM-dd'T'HH:mm:ss.SSSXXXXX"). The
numeric value method is recommended.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if a date parameter was supplied and is in an unknown format.

#### Returns

`[TwarrtData]` containing the requested twarrts.

### `bookmarkAddHandler(_:)`

`POST /api/v3/twitarr/ID/bookmark`

``` swift
func bookmarkAddHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Add a bookmark of the specified `Twarrt`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the twarrt is already bookmarked.

#### Returns

201 Created on success.

### `bookmarkRemoveHandler(_:)`

`POST /api/v3/twitarr/ID/bookmark/remove`

``` swift
func bookmarkRemoveHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Remove a bookmark of the specified `Twarrt`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the user has not bookmarked any twarrts.

### `bookmarksHandler(_:)`

`GET /api/v3/twitarr/bookmarks`

``` swift
func bookmarksHandler(_ req: Request) throws -> EventLoopFuture<[TwarrtData]> 
```

Retrieve all `Twarrt`s the user has bookmarked.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[TwarrtData]` containing all bookmarked posts.

### `likesHandler(_:)`

`GET /api/v3/twitarr/likes`

``` swift
func likesHandler(_ req: Request) throws -> EventLoopFuture<[TwarrtData]> 
```

Retrieve all `Twarrt`s the user has liked.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[TwarrtData]` containing all liked posts.

### `replyHandler(_:)`

`POST /api/v3/twitarr/ID/reply`

``` swift
func replyHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Create a `Twarrt` as a reply to an existing twarrt. If the replyTo twarrt is in
quarantine, the post is rejected.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the replyTo twarrt is in quarantine.

#### Returns

`TwarrtData` containing the twarrt's contents and metadata. HTTP 201 status if successful.

### `twarrtCreateHandler(_:)`

`POST /api/v3/twitarr/create`

``` swift
func twarrtCreateHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Create a new `Twarrt` in the twitarr stream.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`TwarrtData` containing the twarrt's contents and metadata. HTTP 201 status if successful.

### `twarrtDeleteHandler(_:)`

`POST /api/v3/twitarr/ID/delete`
`DELETE /api/v3/twitarr/ID`

``` swift
func twarrtDeleteHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Delete the specified `Twarrt`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if the user is not permitted to delete.

#### Returns

204 No Content on success.

### `twarrtReportHandler(_:)`

`POST /api/v3/twitarr/ID/report`

``` swift
func twarrtReportHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Create a `Report` regarding the specified `Twarrt`. If the twarrt has reached the report
threshold for auto-quarantining, it is quarantined.

> 

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `ReportData` containing an optional accompanying message.

#### Throws

400 error if user has already submitted report.

#### Returns

201 Created on success.

### `twarrtLaughHandler(_:)`

`POST /api/v3/twitarr/ID/laugh`

``` swift
func twarrtLaughHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

Add a "laugh" reaction to the specified `Twarrt`. If there is an existing `LikeType` reaction by the user, it is replaced.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if user is the twarrt's creator.

#### Returns

`TwarrtData` containing the updated like info.

### `twarrtLikeHandler(_:)`

`POST /api/v3/twitarr/ID/like`

``` swift
func twarrtLikeHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

Add a "like" reaction to the specified `Twarrt`. If there is an existing `LikeType` reaction by the user, it is replaced.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if user is the twarrt's creator.

#### Returns

`TwarrtData` containing the updated like info.

### `twarrtLoveHandler(_:)`

`POST /api/v3/twitarr/ID/love`

``` swift
func twarrtLoveHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

Add a "love" reaction to the specified `Twarrt`. If there is an existing `LikeType` reaction by the user, it is replaced.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if user is the twarrt's creator.

#### Returns

`TwarrtData` containing the updated like info.

### `twarrtReactHandler(_:likeType:)`

Add a  reaction to the specified `Twarrt`. If there is an existing `LikeType` reaction by the user, it is replaced.
All 3 reaction handlers use this function as they all do the same thing.

``` swift
func twarrtReactHandler(_ req: Request, likeType: LikeType) throws -> EventLoopFuture<TwarrtData> 
```

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - likeType: The type of reaction being set.

#### Throws

403 error if user is the twarrt's creator.

#### Returns

`TwarrtData` containing the updated like info.

### `twarrtUnreactHandler(_:)`

`POST /api/v3/twitarr/ID/unreact`
`DELETE /api/v3/twitarr/ID/reaction`

``` swift
func twarrtUnreactHandler(_ req: Request) throws -> EventLoopFuture<TwarrtData> 
```

Remove a `LikeType` reaction from the specified `Twarrt`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if user is is the twarrt's creator. 404 if no twarrt with the ID is found.

#### Returns

`TwarrtData` containing the updated like info.

### `twarrtUpdateHandler(_:)`

`POST /api/v3/twitarr/ID/update`

``` swift
func twarrtUpdateHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Update the specified `Twarrt`.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `PostContentData` containing the twarrt's text and image filename.

#### Throws

403 error if user is not twarrt owner or has read-only access.

#### Returns

`TwarrtData` containing the twarrt's contents and metadata.

### `userHandler(_:)`

`GET /api/v3/twitarr/user`

``` swift
func userHandler(_ req: Request) throws -> EventLoopFuture<[TwarrtData]> 
```

Retrieve all `Twarrt`s authored by the user.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[TwarrtData]` containing all twarrts containing mentions.

### `buildTwarrtData(from:user:on:)`

``` swift
func buildTwarrtData(from twarrt: Twarrt, user: User, on req: Request) -> EventLoopFuture<TwarrtData> 
```

### `buildTwarrtData(from:user:on:mutewords:assumeBookmarked:matchHashtag:)`

``` swift
func buildTwarrtData(from twarrts: [Twarrt], user: User, on req: Request, 
			mutewords: [String]? = nil, assumeBookmarked: Bool? = nil, matchHashtag: String? = nil) -> EventLoopFuture<[TwarrtData]> 
```

### `processTwarrtMentions(twarrt:editedText:isCreate:on:)`

``` swift
@discardableResult func processTwarrtMentions(twarrt: Twarrt, editedText: String?, 
			isCreate: Bool = false, on req: Request) -> EventLoopFuture<Void> 
```
