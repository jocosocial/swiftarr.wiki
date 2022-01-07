# UserAccessLevel

All API endpoints are protected by a minimum user access level.
This `enum` structure MUST match the values in `CreateCustomEnums` in SchemaCreation.swift
as this enum is part of the database schema. This enum is also sent out in several Data Transfer Object types.
Think very carefully about modifying these values.

``` swift
public enum UserAccessLevel: String, Codable 
```

## Inheritance

`Codable`, `Comparable`, `String`

## Enumeration Cases

### `unverified`

A user account that has not yet been activated. \[read-only, limited\]

``` swift
case unverified
```

### `banned`

A user account that has been banned. \[cannot log in\]

``` swift
case banned
```

### `quarantined`

A `.verified` user account that has triggered Moderator review. \[read-only\]

``` swift
case quarantined
```

### `verified`

A user account that has been activated for full read-write access.

``` swift
case verified
```

### `client`

A special class of account for registered API clients. \[see `ClientController`\]

``` swift
case client
```

### `moderator`

An account whose owner is part of the Moderator Team.

``` swift
case moderator
```

### `twitarrteam`

Twitarr devs should have their accounts elevated to this level to help handle seamail to 'twitarrteam'

``` swift
case twitarrteam
```

### `tho`

An account officially associated with Management, has access to all `.moderator`
and a subset of `.admin` functions (the non-destructive ones). Can ban users.

``` swift
case tho
```

### `admin`

An Administrator account, unrestricted access.

``` swift
case admin
```

## Methods

### `fromRawString(_:)`

``` swift
static func fromRawString(_ str: String) -> Self? 
```

### `visibleName()`

``` swift
func visibleName() -> String 
```

### `hasAccess(_:)`

Ensures that the access level of self grants at least the access level given in `level`.
That is, UserAccessLevel.admin.hasAccess(.verified) returns true, while moderator.hasAccess(.admin) returns false.
Although this currently uses \> to test, the method could be expanded to non-hierarchy access types--and we may need to,
as `Client`s can make calls that `Moderator`s cannot, and vice versa.

``` swift
func hasAccess(_ level: UserAccessLevel) -> Bool 
```

### `canCreateContent()`

Returns TRUE iff this user is allowed to post their own content and edit or delete content they created..

``` swift
func canCreateContent() -> Bool 
```

### `canEditOthersContent()`

Returns TRUE if this user is allowed to moderate others' content. This includes editing text, removing images, and
deleting posts. This capability does not include the ability to moderate users themselves.

``` swift
func canEditOthersContent() -> Bool 
```

### `canModerateUsers()`

Returns TRUE if this user can change the access level of other users. The access level of Client users cannot be changed,
and only `admin` level users can set other users' access level to equal their own. For example `moderator` users can
change user levels FROM any of \[unverified, banned, quarantined, verified\] TO any of \[unverified, banned, quarantined, verified\].

``` swift
func canModerateUsers() -> Bool 
```

## Operators

### `<`

``` swift
public static func < (lhs: UserAccessLevel, rhs: UserAccessLevel) -> Bool 
```
