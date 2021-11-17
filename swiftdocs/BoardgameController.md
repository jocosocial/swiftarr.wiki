# BoardgameController

Methods for accessing the list of boardgames available in the onboard Games Library.

``` swift
struct BoardgameController: APIRouteCollection 
```

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `getBoardgames(_:)`

`GET /api/v3/boardgames`

``` swift
func getBoardgames(_ req: Request) throws -> EventLoopFuture<BoardgameResponseData> 
```

Returns an array of boardgames in a structure designed to support pagination. Can be called while not logged in;
if logged in favorite information is returned.

**URL Query Parameters**

  - `?search=STRING` - Only show boardgames whose title contains the given string.

  - `?favorite=TRUE` - Only return boardgames that have been favorited by current user.

  - `?start=INT` - Offset from start of results set

  - `?limit=INT` - the maximum number of games to retrieve: 1-200, default is 50.

#### Returns

[[BoardgameResponseData]]

### `getBoardgame(_:)`

\`GET /api/v3/boardgames/:boardgameID

``` swift
func getBoardgame(_ req: Request) throws -> EventLoopFuture<BoardgameData> 
```

Gets a single boardgame referenced by ID. Can be called while not logged in; if logged in favorite information is returned.

#### Parameters

  - boardgameID: in URL path

#### Returns

[[BoardgameData]]

### `getExpansions(_:)`

`GET /api/v3/boardgames/expansions/:boardgameID`

``` swift
func getExpansions(_ req: Request) throws -> EventLoopFuture<[BoardgameData]> 
```

Given a boardgameID for either a base game or an expansion, returns the base game and all expansions.

#### Parameters

  - boardgameID: in URL path

#### Throws

400 error if the event was not favorited.

#### Returns

An array of [[BoardgameData]]. First item is the base game, other items are expansions.

### `addFavorite(_:)`

`POST /api/v3/boardgames/:boardgameID/favorite`

``` swift
func addFavorite(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Add the specified `Boardgame` to the user's favorite boardgame list. Must be logged in

#### Parameters

  - boardgameID: in URL path

#### Returns

201 Created on success.

### `removeFavorite(_:)`

`POST /api/v3/boardgames/:boardgameID/favorite/remove`
`DELETE /api/v3/boardgames/:boardgameID/favorite`

``` swift
func removeFavorite(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Remove the specified `Boardgame` from the user's boardgame favorite list.

#### Parameters

  - boardgameID: in URL path

#### Returns

204 No Content on success.

### `buildBoardgameData(for:games:on:)`

``` swift
func buildBoardgameData(for user: UserCacheData?, games: [Boardgame], on db: Database) throws -> EventLoopFuture<[BoardgameData]> 
```
