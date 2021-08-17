# UserProfileData

Used to edit the current user's profile contents. For profile data on other users, see `ProfilePublicData`.

``` swift
struct UserProfileData: Content 
```

Required by:

  - `POST /api/v3/user/profile`

Returned by:

  - `GET /api/v3/user/profile`

  - `POST /api/v3/user/profile`

See `UserController.profileHandler(_:)`, `UserController.profileUpdateHandler(_:data:)`.

## Inheritance

`Content`

## Initializers

### `init(user:)`

``` swift
init(user: User) throws 
```

## Properties

### `username`

The user's username. \[not editable here\]

``` swift
let username: String
```

### `about`

An optional blurb about the user.

``` swift
var about: String?
```

### `displayName`

An optional name for display alongside the username.

``` swift
var displayName: String?
```

### `email`

An optional email address.

``` swift
var email: String?
```

### `homeLocation`

An optional home location (e.g. city).

``` swift
var homeLocation: String?
```

### `message`

An optional greeting/message to visitors of the profile.

``` swift
var message: String?
```

### `preferredPronoun`

An optional preferred form of address.

``` swift
var preferredPronoun: String?
```

### `realName`

An optional real name of the user.

``` swift
var realName: String?
```

### `roomNumber`

An optional ship cabin number.

``` swift
var roomNumber: String?
```

### `limitAccess`

Whether display of the optional fields' data should be limited to logged in users.

``` swift
var limitAccess: Bool
```
