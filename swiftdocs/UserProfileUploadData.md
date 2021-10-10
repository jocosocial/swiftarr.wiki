# UserProfileUploadData

Used to edit the current user's profile contents. For profile data on users, see `ProfilePublicData`.

``` swift
public struct UserProfileUploadData: Content 
```

Required by:

  - `POST /api/v3/user/profile`

Returned by:

  - `GET /api/v3/user/profile`

  - `POST /api/v3/user/profile`

See `UserController.profileHandler(_:)`, `UserController.profileUpdateHandler(_:data:)`.

## Inheritance

`Content`, `RCFValidatable`

## Initializers

### `init(user:)`

``` swift
init(user: User) throws 
```

## Properties

### `header`

Basic info about the user--their ID, username, displayname, and avatar image. May be nil on POST.

``` swift
var header: UserHeader?
```

### `displayName`

The displayName, again. Will be equal to header.displayName in results. When POSTing, set this field to update displayName.

``` swift
var displayName: String?
```

### `realName`

An optional real name of the user.

``` swift
var realName: String?
```

### `preferredPronoun`

An optional preferred form of address.

``` swift
var preferredPronoun: String?
```

### `homeLocation`

An optional home location (e.g. city).

``` swift
var homeLocation: String?
```

### `roomNumber`

An optional ship cabin number.

``` swift
var roomNumber: String?
```

### `email`

An optional email address.

``` swift
var email: String?
```

### `message`

An optional short greeting/message to visitors of the profile.

``` swift
var message: String?
```

### `about`

An optional blurb about the user.

``` swift
var about: String?
```

## Methods

### `runValidations(using:)`

``` swift
func runValidations(using decoder: ValidatingDecoder) throws 
```
