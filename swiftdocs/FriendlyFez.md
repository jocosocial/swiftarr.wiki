# FriendlyFez

``` swift
final class FriendlyFez: Model 
```

## Inheritance

`Model`, [`Reportable`](/swiftdocs/Reportable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(owner:fezType:title:info:location:startTime:endTime:minCapacity:maxCapacity:)`

Initializes a new FriendlyFez.

``` swift
init(
        owner: User,
        fezType: FezType,
        title: String = "",
		info: String = "",
		location: String?,
		startTime: Date?,
		endTime: Date?,
		minCapacity: Int = 0,
		maxCapacity: Int
    ) throws 
```

#### Parameters

  - owner: The ID of the owning entity.
  - barrelType: The type of information the barrel holds.
  - name: A name for the barrel.
  - modelUUIDs: The IDs of UUID-model barrel contents.
  - userInfo: A dictionary that holds string-type barrel contents.

### `init(owner:)`

Initializes a closed FriendlyFez, also known as a Chat session.

``` swift
init(owner: User) throws 
```

## Properties

### `reportType`

The report type for `FriendlyFez` reports.

``` swift
var reportType: ReportType 
```

### `authorUUID`

Standardizes how to get the author ID of a Reportable object.

``` swift
var authorUUID: UUID 
```

### `autoQuarantineThreshold`

No auto quarantine for fezzes.

``` swift
var autoQuarantineThreshold: Int 
```

### `schema`

``` swift
static let schema = "friendlyfez"
```

### `id`

Unique ID for this Fez.

``` swift
@ID(key: .id) var id: UUID?
```

### `fezType`

The type of fez; what its purpose is..

``` swift
@Field(key: "fezType") var fezType: FezType
```

### `title`

The title of the fez.

``` swift
@Field(key: "title") var title: String
```

### `info`

A longer description of what the fez is about? Seems like this info could just go in the first post.

``` swift
@Field(key: "info") var info: String
```

### `location`

Where the fez is happening.

``` swift
@Field(key: "location") var location: String?
```

### `moderationStatus`

Moderators can set several statuses on fezPosts that modify editability and visibility.

``` swift
@Enum(key: "mod_status") var moderationStatus: ContentModerationStatus
```

### `startTime`

Start time for the fez. Only meaningful for public fezzes that are organizing an activity.

``` swift
@Field(key: "start_time") var startTime: Date?
```

### `endTime`

End  time for the fez.

``` swift
@Field(key: "end_time") var endTime: Date?
```

### `minCapacity`

A minimum headcount needed for the fez to happen. Clients may want to highlight fezzes that are below min capacity in order to
encourage users to join.

``` swift
@Field(key: "min_capacity") var minCapacity: Int
```

### `maxCapacity`

The max numbert of participants. The first `max_capacity` members of `participantArray`are the current participants; the rest
of the array is the waitlist.

``` swift
@Field(key: "max_capacity") var maxCapacity: Int
```

### `postCount`

The number of posts in the fez. Should be equal to fezPosts.count. Value is cached here for quick access. When returning this value to a user,
we subtrract the `hiddenCount` from the user's `FezParticipant` structure. Thus, different users could see differnt counts for the same fez.

``` swift
@Field(key: "post_count") var postCount: Int
```

### `cancelled`

``` swift
@Field(key: "cancelled") var cancelled: Bool
```

### `participantArray`

An ordered list of participants in the fez. Newly joined members are appended to the array, meaning this array stays sorted by join time..

``` swift
@Field(key: "participant_array") var participantArray: [UUID]
```

### `owner`

The creator of the fez.

``` swift
@Parent(key: "owner") var owner: User
```

### `participants`

The participants in the fez. The pivot `FezParticipant` also maintains the read count for each participant.

``` swift
@Siblings(through: FezParticipant.self, from: \.$fez, to: \.$user) var participants: [User]
```

### `fezPosts`

The posts participants have made in the fez.

``` swift
@Children(for: \.$fez) var fezPosts: [FezPost]	
```

### `edits`

The child `FriendlyFezEdit` accountability records of the fez.

``` swift
@Children(for: \.$fez) var edits: [FriendlyFezEdit]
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

## Methods

### `createClosedFez(owner:participants:on:)`

``` swift
static func createClosedFez( owner: User, participants: [User], on db: Database) throws -> EventLoopFuture<FriendlyFez> 
```
