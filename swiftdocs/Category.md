# Category

Categories are used to organize Twit-arr `Forum`s into a managable structure. All `Forum`s
belong to a single `Category`. A category is classified as one of two types:​ "admin"
(an administratively controlled set of forums) or "user" (users can create forums).

``` swift
final class Category: Model 
```

## Inheritance

`Model`

## Initializers

### `init()`

``` swift
init() 
```

### `init(title:viewAccess:createForumAccess:)`

Initializes a new Category.

``` swift
init(
        title: String,
        viewAccess: UserAccessLevel = .quarantined,
        createForumAccess: UserAccessLevel = .verified
    ) 
```

#### Parameters

  - title: The title for the the category.
  - isRestricted: Whether users can create forums in the category.

## Properties

### `schema`

``` swift
static let schema = "categories"
```

### `id`

The category's ID.

``` swift
@ID(key: .id) var id: UUID?
```

### `title`

The title of the category.

``` swift
@Field(key: "title") var title: String
```

### `accessLevelToView`

Minimum access level to view posts in this category. Usually set to `.quarantined`. But, a category reserved for moderators only
could have this set to `.moderator`.

``` swift
@Field(key: "view_access_level") var accessLevelToView: UserAccessLevel
```

### `accessLevelToCreate`

Minimum access level to create threads in this category. Usually set to `.verified`.  Setting this to a value less than verified won't work as
those users cannot create any content. This setting does not govern posting in existing threads. An admin could create a thread in an admin-only
forum and leave it unlocked so that anyone that can see the thread can post in it. Or, they could lock the thread, preventing posting.

``` swift
@Field(key: "create_access_level") var accessLevelToCreate: UserAccessLevel
```

### `forumCount`

The number of forums containted in this Category. Should always be equal to forums.count.

``` swift
@Field(key: "forumCount") var forumCount: Int32
```

### `createdAt`

Timestamp of the model's creation, set automatically.

``` swift
@Timestamp(key: "created_at", on: .create) var createdAt: Date?
```

### `updatedAt`

Timestamp of the model's last update, set automatically.

``` swift
@Timestamp(key: "updated_at", on: .update) var updatedAt: Date?
```

### `deletedAt`

Timestamp of the model's soft-deletion, set automatically.

``` swift
@Timestamp(key: "deleted_at", on: .delete) var deletedAt: Date?
```

### `forums`

The `Forum`s belonging to the category.

``` swift
@Children(for: \.$category) var forums: [Forum]
```
