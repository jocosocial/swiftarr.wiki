# AlertKeywordData

Used to obtain the user's current list of alert keywords.

``` swift
public struct AlertKeywordData: Content 
```

Returned by:

  - `GET /api/v3/user/alertwords`

  - `POST /api/v3/user/alertwords/add/STRING`

  - `POST /api/v3/user/alertwords/remove/STRING`

See `UserController.alertwordsHandler(_:)`, `UserController.alertwordsAddHandler(_:)`,
`UserController.alertwordsRemoveHandler(_:)`.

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
