# ModeratorActionType

Describes the type of action a moderator took. This enum is used both in the ModeratorAction Model, and in several Moderation DTOs.
Be careful when modifying this. Not all ModeratorActionTypes are applicable to all ReportTypes.

``` swift
public enum ModeratorActionType: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `post`

The moderator has created a post, but is posting as @moderator or @twitarrTeam. 'Post' could be a twarrt, forum post, or fez post.

``` swift
case post
```

### `edit`

The moderator edited a piece of content owned by somebody else. For `user` content, this means the profile fields (custom avatar images can't be
edited by mods, only deleted).

``` swift
case edit
```

### `delete`

The moderator deleted somebody else's content. For `user` content, this means the user photo (users and profile fields can't be deleted).

``` swift
case delete
```

### `move`

The moderator moved somebody's content to another place. Currently this means they moved a forum to a new category.

``` swift
case move
```

### `quarantine`

The moderator has quarantined a user or a piece of content. Quarantined content still exists, but the server replaces the contents with a quarantine message.
A quarantined user can still read content, but cannot post or edit.

``` swift
case quarantine
```

### `markReviewed`

If enough users report on some content (e.g. a twarrt or forum post), that content will get auto-quarantined. A mod can review the content and if it's not in violation
they can set it's modStatus to `markReviewed` to indicate the content is OK. This protects the content from auto-quarantining.

``` swift
case markReviewed
```

### `lock`

The moderator has locked a piece of content. Locking prevents the owner from modifying the content; locking a forum or fez prevents new messages
from being posted.

``` swift
case lock
```

### `unlock`

The moderator has unlocked a piece of content.

``` swift
case unlock
```

### `accessLevelUnverified`

The mod set the `userAccessLevel` of a user to `.unverified`

``` swift
case accessLevelUnverified
```

### `accessLevelBanned`

The mod set the `userAccessLevel` of a user to `.banned`

``` swift
case accessLevelBanned
```

### `accessLevelQuarantined`

The mod set the `userAccessLevel` of a user to `.quarantined`

``` swift
case accessLevelQuarantined
```

### `accessLevelVerified`

The mod set the `userAccessLevel` of a user to `.verified`

``` swift
case accessLevelVerified
```

### `tempQuarantine`

The mod set a temporary quarantine on the user.

``` swift
case tempQuarantine
```

### `tempQuarantineCleared`

The mod cleared a temporary quarantine on the user.

``` swift
case tempQuarantineCleared
```

## Methods

### `setFromModerationStatus(_:)`

``` swift
static func setFromModerationStatus(_ status: ContentModerationStatus) -> Self 
```

### `setFromAccessLevel(_:)`

Returns nil for access levels that can't be set normally

``` swift
static func setFromAccessLevel(_ level: UserAccessLevel) -> Self? 
```
