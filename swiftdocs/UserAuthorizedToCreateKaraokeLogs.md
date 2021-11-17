# UserAuthorizedToCreateKaraokeLogs

A bool, wrapped in a struct. Used for the results of user capability queries.

``` swift
public struct UserAuthorizedToCreateKaraokeLogs: Content 
```

Required by:

  - `POST /api/v3/karaoke/userIsManager`

See `UserController.createHandler(_:data:)`, `UserController.addHandler(_:data:)`.

## Inheritance

`Content`

## Properties

### `isAuthorized`

TRUE if the user is authorized to add entries to the Karaoke Performed Song Log.

``` swift
var isAuthorized: Bool
```
