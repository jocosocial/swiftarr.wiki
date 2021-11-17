# KaraokePerformedSongsData

Returns information about songs that have been performed in the Karaoke Lounge onboard.

``` swift
public struct KaraokePerformedSongsData: Content 
```

Returned by: `GET /api/v3/karaoke/performance`
Incorporated into: `KaraokeSongData`, which itself is incorporated into \`KaraokeSongResponseData

## Inheritance

`Content`

## Properties

### `artist`

The artist that originally performed this song.

``` swift
var artist: String
```

### `songName`

The title of the song.

``` swift
var songName: String
```

### `performers`

The person or people aboard the boat who performed this song in the Karaoke Lounge.

``` swift
var performers: String
```

### `time`

The time the performance was logged -- this is usually the time the song was performed.

``` swift
var time: Date
```
