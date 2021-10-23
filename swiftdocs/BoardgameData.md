# BoardgameData

Used to obtain a list of board games.

``` swift
public struct BoardgameData: Content 
```

Each year there's a list of boardgames published that'll be brought onboard for the games library. The board game data is produced
by running a script that pulls game data from `http://boardgamegeek.com`'s API and merging it with the games library table.

&#16;Games in the library may not match anything in BGG's database (or we can't find a match), so all the BGG fields are optional.

Returned by:

  - `GET /api/v3/boardgames` (inside `BoardgameResponseData`)

  - `GET /api/v3/boardgames/:boardgameID`

  - `GET /api/v3/boardgames/expansions/:boardgameID`

See `BoardgameController.getBoardgames(_:)`, `BoardgameController.getExpansions(_:)`.

## Inheritance

`Content`

## Initializers

### `init(game:isFavorite:)`

``` swift
init(game: Boardgame, isFavorite: Bool = false) throws 
```

## Properties

### `gameID`

``` swift
var gameID: UUID
```

### `gameName`

Name from the JoCo boardgame list

``` swift
var gameName: String
```

### `numCopies`

How many copies are being brought aboard.

``` swift
var numCopies: Int
```

### `donatedBy`

Some games each year are loaned to the library by specific people.

``` swift
var donatedBy: String?
```

### `notes`

Any notes on the game (specific printing, wear and tear)

``` swift
var notes: String?
```

### `yearPublished`

From BoardGameGeek's API.

``` swift
var yearPublished: String?
```

### `gameDescription`

From BGG's API. Usually several paragraphs.

``` swift
var gameDescription: String?
```

### `minPlayers`

From BGG's API.

``` swift
var minPlayers: Int?
```

### `maxPlayers`

From BGG's API.

``` swift
var maxPlayers: Int?
```

### `minPlayingTime`

From BGG's API. Playtime in minutes.

``` swift
var minPlayingTime: Int?
```

### `maxPlayingTime`

From BGG's API. Playtime in minutes.

``` swift
var maxPlayingTime: Int?
```

### `avgPlayingTime`

From BGG's API. Playtime in minutes.

``` swift
var avgPlayingTime: Int?
```

### `minAge`

From BGG's API. Suggested min player age in years. Min age could be determined by complexity or content.

``` swift
var minAge: Int?
```

### `numRatings`

From BGG's API. How many BGG reviewers submitted ratings.

``` swift
var numRatings: Int?
```

### `avgRating`

From BGG's API. Average game rating. Members can rate games with scores in the range 1...10

``` swift
var avgRating: Float?
```

### `complexity`

From BGG's API. Members can score a games' complexity on a scale of 1...5, where 1 is Light and 5 is Heavy.

``` swift
var complexity: Float?
```

### `isExpansion`

TRUE if this entry is an expansion for another game. Weirdly, the games library may not actually have the base game.
At any rate, the base game is usually a requirement to play an expansion, and both must be checked out together.

``` swift
var isExpansion: Bool
```

### `isFavorite`

TRUE if the user has favorited the game. FALSE if no one is logged in.

``` swift
var isFavorite: Bool
```
