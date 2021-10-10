# FezData

Used to return a `FriendlyFez`'s data.

``` swift
public struct FezData: Content, ResponseEncodable 
```

Returned by these methods, with `members` set to nil.

  - `POST /api/v3/fez/create`

  - `POST /api/v3/fez/ID/join`

  - `POST /api/v3/fez/ID/unjoin`

  - `GET /api/v3/fez/joined`

  - `GET /api/v3/fez/open`

  - `GET /api/v3/fez/owner`

  - `POST /api/v3/fez/ID/user/ID/add`

  - `POST /api/v3/fez/ID/user/ID/remove`

  - `POST /api/v3/fez/ID/cancel`

Returned by these  methods, with `members` populated.

  - `GET /api/v3/fez/ID`

  - `POST /api/v3/fez/ID/post`

  - `POST /api/v3/fex/ID/post/ID/delete`
    See `FezController.createHandler(_:data:)`, `FezController.joinHandler(_:)`,
    `FezController.unjoinHandler(_:)`, `FezController.joinedHandler(_:)`
    `FezController.openhandler(_:)`, `FezController.ownerHandler(_:)`,
    `FezController.userAddHandler(_:)`, `FezController.userRemoveHandler(_:)`,
    `FezController.cancelHandler(_:)`.

## Inheritance

`Content`, `ResponseEncodable`

## Initializers

### `init(fez:owner:)`

``` swift
init(fez: FriendlyFez, owner: UserHeader) throws 
```

## Properties

### `fezID`

The ID of the fez.

``` swift
var fezID: UUID
```

### `owner`

The fez's owner.

``` swift
var owner: UserHeader
```

### `fezType`

The `FezType` .label of the fez.

``` swift
var fezType: FezType
```

### `title`

The title of the fez.

``` swift
var title: String
```

### `info`

A description of the fez.

``` swift
var info: String
```

### `startTime`

The starting time of the fez.

``` swift
var startTime: Date?
```

### `endTime`

The ending time of the fez.

``` swift
var endTime: Date?
```

### `location`

The location for the fez.

``` swift
var location: String?
```

### `participantCount`

How many users are currently members of the fez. Can be larger than maxParticipants; which indicates a waitlist.

``` swift
var participantCount: Int
```

### `minParticipants`

The min number of people for the activity. Set by the host. Fezzes may?? auto-cancel if the minimum participant count isn't met when the fez is scheduled to start.

``` swift
var minParticipants: Int
```

### `maxParticipants`

The max number of people for the activity. Set by the host.

``` swift
var maxParticipants: Int
```

### `cancelled`

TRUE if the fez has been cancelled by the owner. Cancelled fezzes should display CANCELLED so users know not to show up, but cancelled fezzes are not deleted.

``` swift
var cancelled: Bool
```

### `lastModificationTime`

The most recent of:​ Creation time for the fez, time of the last post (may not exactly match post time), user add/remove, or update to fezzes' fields.

``` swift
var lastModificationTime: Date
```

### `members`

Will be nil if user is not a member of the fez (in the participant or waiting lists).

``` swift
var members: MembersOnlyData?
```
