# ProfilePublicData

Used to return a user's public profile contents. For viewing/editing a user's own profile, see `UserProfileData`.

``` swift
public struct ProfilePublicData: Content 
```

Returned by: `GET /api/v3/users/ID/profile`

See `UsersController.profileHandler(_:)`.

## Inheritance

`Content`

## Initializers

### `init(user:note:requesterAccessLevel:)`

``` swift
init(user: User, note: String?, requesterAccessLevel: UserAccessLevel) throws 
```

## Properties

### `header`

Basic info abou thte user--their ID, username, displayname, and avatar image.

``` swift
var header: UserHeader
```

### `realName`

An optional real world name of the user.

``` swift
var realName: String
```

### `preferredPronoun`

An optional preferred pronoun or form of address.

``` swift
var preferredPronoun: String
```

### `homeLocation`

An optional home location for the user.

``` swift
var homeLocation: String
```

### `roomNumber`

An optional cabin number for the user.

``` swift
var roomNumber: String
```

### `email`

An optional email address for the user.

``` swift
var email: String
```

### `about`

An optional blurb about the user.

``` swift
var about: String
```

### `message`

An optional greeting/message to visitors of the profile.

``` swift
var message: String
```

### `note`

A UserNote owned by the visiting user, about the profile's user (see `UserNote`).

``` swift
var note: String?
```
