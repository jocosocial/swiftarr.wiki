# MuteKeywordData

Used to obtain the user's current list of keywords for muting public content.

``` swift
public struct MuteKeywordData: Content 
```

Returned by:

  - `GET /api/v3/user/mutewords`

  - `POST /api/v3/user/mutewords/add/STRING`

  - `POST /api/v3/user/mutewords/remove/STRING`

See `UserController.mutewordsHandler(_:)`, `UserController.mutewordsAddHandler(_:)`,
`UserController.mutewordsRemoveHandler(_:)`.

## Inheritance

`Content`

## Properties

### `name`

The name of the barrel.

``` swift
let name: String
```

### `keywords`

The muted keywords.

``` swift
var keywords: [String]
```
