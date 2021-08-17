# ProfileEdit

When a `UserProfile` is edited, a `ProfileEdit` is created and associated with the
profile. The `ProfileEdit` records the state of the profile just before the edit occurred.

``` swift
final class ProfileEdit: Model 
```

This is done for accountability purposes and the data collected is intended to be viewable
only by users with an access level of `.moderator` or above.

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(target:editor:)`

Initializes a new ProfileEdit.

``` swift
init(target: User, editor: User) throws 
```

#### Parameters

  - target: The `User` whose profile data was changed.
  - editor: The `User` who performed the edit.

## Properties

### `schema`

``` swift
static let schema = "profileedits"
```

### `id`

The edit's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `profileData`

The `UserProfileData` contents of the user's profile

``` swift
@OptionalField(key: "profileData") var profileData: UserProfileData?
```

### `profileImage`

The user's userImage filename.

``` swift
@OptionalField(key: "profileImage") var profileImage: String?
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `user`

The `User` whose profile got edited.

``` swift
@Parent(key: "user") var user: User
```

### `editor`

The `User` that performed the edit. Equal to `user` if someone's editing their own profile.

``` swift
@Parent(key: "editor") var editor: User
```
