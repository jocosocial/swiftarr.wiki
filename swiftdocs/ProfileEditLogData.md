# ProfileEditLogData

Used to return data moderators need to view previous edits a user made to their profile.
This structure will have either the `profileData` or `profileImage` field populated.
An array of these stucts is placed inside `ProfileModerationData`.

``` swift
public struct ProfileEditLogData: Content 
```

## Inheritance

`Content`

## Initializers

### `init(_:on:)`

``` swift
init(_ edit: ProfileEdit, on req: Request) throws 
```

## Properties

### `editID`

``` swift
var editID: UUID
```

### `createdAt`

``` swift
var createdAt: Date
```

### `author`

``` swift
var author: UserHeader
```

### `profileData`

``` swift
var profileData: UserProfileUploadData?
```

### `profileImage`

``` swift
var profileImage: String?
```
