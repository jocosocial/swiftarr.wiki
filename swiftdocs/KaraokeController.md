# KaraokeController

Methods for accessing the list of boardgames available in the onboard Games Library.

``` swift
struct KaraokeController: APIRouteCollection 
```

## Inheritance

`APIRouteCollection`

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `getKaraokeSongs(_:)`

`GET /api/v3/karaoke`

``` swift
func getKaraokeSongs(_ req: Request) throws -> EventLoopFuture<KaraokeSongResponseData> 
```

Returns an array of karaoke songs in a structure designed to support pagination. Can be called while not logged in;
if logged in favorite information is returned.

This call can't be used to browse the entire ~25000 song library. You must specify either a search string with \>2 chars, or
specify favorites=true.

**URL Query Parameters**

  - `?search=STRING` - Only show songs whose artist or title contains the given string.

  - `?favorite=TRUE` - Only return songs that have been favorited by current user.

  - `?start=INT` - Offset from start of results set

  - `?limit=INT` - the maximum number of songs to retrieve: 1-200, default is 50.

#### Returns

[[KaraokeSongResponseData]]

### `getKaraokeSong(_:)`

`GET /api/v3/karaoke/:song_id`

``` swift
func getKaraokeSong(_ req: Request) throws -> EventLoopFuture<KaraokeSongData> 
```

Returns a single karaoke song. Can be called while not logged in; if logged in favorite information is returned.

#### Returns

[[KaraokeSongData]]

### `getLatestPerformedSongs(_:)`

`GET /api/v3/karaoke/performance`

``` swift
func getLatestPerformedSongs(_ req: Request) throws -> EventLoopFuture<[KaraokePerformedSongsData]> 
```

Returns an array of the 10 most recent karaoke songs that have been marked as being performed.
Can be called while not logged in; if logged in favorite information is returned.

Intent of this call is to let people see what's been happening recently in the karaoke lounge without making a complete index of
`who sang what song when` available.

#### Returns

An array of up to 10 [[KaraokePerformedSongsData]]

### `addFavorite(_:)`

`POST /api/v3/karaoke/:songID/favorite`

``` swift
func addFavorite(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Add the specified `Boardgame` to the user's favorite boardgame list. Must be logged in

#### Parameters

  - boardgameID: in URL path

#### Returns

201 Created on success.

### `removeFavorite(_:)`

`POST /api/v3/karaoke/:songID/favorite/remove`
`DELETE /api/v3/karaoke/:songID/favorite`

``` swift
func removeFavorite(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Remove the specified `Boardgame` from the user's boardgame favorite list.

#### Parameters

  - boardgameID: in URL path

#### Returns

204 No Content on success.

### `userCanLogKaraokeSongPerformances(_:)`

`GET /api/v3/karaoke/userismanager`

``` swift
func userCanLogKaraokeSongPerformances(_ req: Request) throws -> EventLoopFuture<UserAuthorizedToCreateKaraokeLogs> 
```

#### Returns

201 Created on success.

### `logSongPerformance(_:)`

`POST /api/v3/karaoke/:songID/logperformance`

``` swift
func logSongPerformance(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Allows authorized users to created log entries for karaoke performances. Each log entry is timestamped, references a song in the Karaoke song
catalog, and has a freeform text field for entering the song performer(s). Song performers don't need to be Twit-arr users and may not have accounts,
but @mentions in the note field should be processed.

#### Parameters

  - songID: in URL path
  - note: [[NoteCreateData]] in request body

#### Returns

201 Created on success.
