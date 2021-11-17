# KaraokeSongResponseData

Wraps an array of `KaraokeSongData` with information for pagination.
`KaraokeSongData` returns data about a single song.

``` swift
public struct KaraokeSongResponseData: Content 
```

Returned by: `GET /api/v3/karaoke`
See `KaraokeController.getKaraokeSongs()`.

## Inheritance

`Content`

## Properties

### `totalSongs`

How many songs are in the found set. The found set is sorted by Artist, then by Song Title. The found set may often be larger than `songs.count`.

``` swift
var totalSongs: Int
```

### `start`

The offset within the found set to begin returning results.

``` swift
var start: Int
```

### `limit`

How many results to return.

``` swift
var limit: Int
```

### `songs`

The array of songs that match

``` swift
var songs: [KaraokeSongData]
```
