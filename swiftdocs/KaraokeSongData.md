# KaraokeSongData

Returns information about a song in the Karaoke Song Library.

``` swift
public struct KaraokeSongData: Content 
```

Returned by: `GET /api/v3/karaoke/:song_id`
Incorporated into: `KaraokeSongResponseData`

## Inheritance

`Content`

## Initializers

### `init(with:isFavorite:)`

``` swift
init(with song: KaraokeSong, isFavorite: Bool) throws 
```

## Properties

### `songID`

The database ID of the song. Used to mark favorite songs and to log song performances.

``` swift
var songID: UUID
```

### `artist`

The artist or band that produced the song.

``` swift
var artist: String
```

### `songName`

The title of the song

``` swift
var songName: String
```

### `isMidi`

If TRUE, this song is a MIDI track.

``` swift
var isMidi: Bool
```

### `isVoiceReduced`

If TRUE, this track is the regular released version of the song, post-processed with voice removal software.
If FALSE, the track is (assumedly) the karaoke mix of the track.

``` swift
var isVoiceReduced: Bool
```

### `isFavorite`

TRUE if this user has favorited this song. Always FALSE if not logged in.

``` swift
var isFavorite: Bool
```

### `performances`

An array of performances of this song in the Karaoke Lounge on boat this year. \[\] if the song hasn't been performed.

``` swift
var performances: [KaraokePerformedSongsData]
```
