# BoardgameResponseData

Wraps an array of `BoardgameData` with info needed to paginate the result set.

``` swift
public struct BoardgameResponseData: Content 
```

Returned by:

  - `GET /api/v3/boardgames`

## Inheritance

`Content`

## Properties

### `totalGames`

How many games are in the result set. If the request included a filter, this value will contain the total number of games that match the filter.

``` swift
var totalGames: Int
```

### `start`

The initial offset into the resultSet array. 0 based.

``` swift
var start: Int
```

### `limit`

How many results are to be returned.

``` swift
var limit: Int
```

### `gameArray`

Array of boardgames.

``` swift
var gameArray: [BoardgameData]
```
