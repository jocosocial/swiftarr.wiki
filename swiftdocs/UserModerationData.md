# UserModerationData

Used to return data a moderator needs to moderate a user.

``` swift
public struct UserModerationData: Content 
```

Returned by:

  - `GET /api/v3/mod/user/id`

See `ModerationController.userModerationHandler(_:)`

## Inheritance

`Content`

## Initializers

### `init(user:subAccounts:reports:)`

``` swift
init(user: User, subAccounts: [User], reports: [ReportModerationData]) throws 
```

## Properties

### `header`

'Main' account for this user

``` swift
var header: UserHeader
```

### `subAccounts`

Sub-accounts that this user has created.

``` swift
var subAccounts: [UserHeader]
```

### `accessLevel`

This user's access level. Main user and all sub accounts share an access level.

``` swift
var accessLevel: UserAccessLevel
```

### `tempQuarantineEndTime`

If this user is temporarily quarantined, this will contain the end time for the quarantine. While quarantined, the user can log in and read content as normal
but cannot create content in any public area (posts, edit posts, create forums, participate in FriendlyFezzes, or edit their profile).

``` swift
var tempQuarantineEndTime: Date?
```

### `reports`

All reports against any user account this user controls.

``` swift
var reports: [ReportModerationData]
```
