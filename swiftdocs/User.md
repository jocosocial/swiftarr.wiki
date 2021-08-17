# User

All accounts are of class `User`.

``` swift
final class User: Model 
```

The terms "account" and "sub-account" used throughout this documentatiion are all
instances of User. The terms "primary account", "parent account" and "master account"
are used interchangeably to refer to any account that is not a sub-account.

A primary account holds the access level, verification token and recovery key, and all
sub-accounts (if any) inherit these three credentials.

`.id` and `.parentID` are provisioned automatically, by the model protocols and
`UsersController` account creation handlers respectively. `.createdAt`, `.updatedAt` and
`.deletedAt` are all maintained automatically by the model protocols and should never be
otherwise modified.

## Inheritance

`Model`, `ModelAuthenticatable`, [`Reportable`](/swiftdocs/Reportable)

## Initializers

### `init()`

``` swift
init() 
```

### `init(username:password:recoveryKey:verification:parent:accessLevel:recoveryAttempts:reports:profileUpdatedAt:)`

Initializes a new User.

``` swift
init(
        username: String,
        password: String,
        recoveryKey: String,
        verification: String? = nil,
        parent: User? = nil,
        accessLevel: UserAccessLevel,
        recoveryAttempts: Int = 0,
        reports: Int = 0,
        profileUpdatedAt: Date = Date(timeIntervalSince1970: 0)
    ) 
```

#### Parameters

  - username: The user's username, unadorned (e.g. "grundoon", not "@grundoon").
  - password: A `BCrypt` hash of the user's password. Please **never** store actual passwords.
  - recoveryKey: A `BCrypt` hash of the user's recovery key. Please **never** store the actual key.
  - verification: A token of known identity, such as a provided code or a verified email address. `nil` if not yet verified.
  - parent: If a sub-account, the `id` of the master acount, otherwise `nil`.
  - accessLevel: The user's access level (see `UserAccessLevel`).
  - recoveryAttempts: The number of successive failed attempts at password recovery, initially 0.
  - reports: The total number of reports made on the user's posts, initially 0.
  - profileUpdatedAt: The timestamp of the associated profile's last update, initially epoch.

## Properties

### `usernameKey`

Required username key for HTTP Basic Authorization.

``` swift
static let usernameKey = \User.$username
```

### `passwordHashKey`

Required password key for HTTP Basic Authorization.

``` swift
static let passwordHashKey = \User.$password
```

### `reportType`

The report type for `User` reports.

``` swift
var reportType: ReportType 
```

### `authorUUID`

``` swift
var authorUUID: UUID 
```

### `autoQuarantineThreshold`

``` swift
var autoQuarantineThreshold: Int 
```

### `schema`

``` swift
static let schema = "users"
```

### `id`

The user's ID, provisioned automatically.

``` swift
@ID(key: .id) var id: UUID?
```

### `username`

The user's publicly viewable username.

``` swift
@Field(key: "username") var username: String
```

### `displayName`

An optional name for display alongside the username. "Display Name (@username)"

``` swift
@OptionalField(key: "displayName") var displayName: String?
```

### `realName`

An optional real world name for the user.

``` swift
@OptionalField(key: "realName") var realName: String?
```

### `userSearch`

Concatenation of displayName + (@username) + realName, to speed search by name.

``` swift
@Field(key: "userSearch") var userSearch: String
```

### `password`

The user's password, encrypted to BCrypt hash value.

``` swift
@Field(key: "password") var password: String
```

### `recoveryKey`

The user's recovery key, encrypted to BCrypt hash value.

``` swift
@Field(key: "recoveryKey") var recoveryKey: String
```

### `verification`

The registration code (or other identifier) used to activate the user
for full read-write access. Prefixed with "\*" after being used for password recovery.

``` swift
@OptionalField(key: "verification") var verification: String?
```

### `accessLevel`

The user's `UserAccessLevel`, set to `.unverified` at time of creation,
or to the parent's access level if a sub-account.

``` swift
@Field(key: "accessLevel") var accessLevel: UserAccessLevel
```

### `moderationStatus`

Only refers to the user's ability to change their profile. Think of the profile fields as content, and mods can quarantine or lock that content,
separate from outright banning a user.

``` swift
@Enum(key: "moderationStatus") var moderationStatus: ContentModerationStatus
```

### `recoveryAttempts`

Number of successive failed attempts at password recovery.

``` swift
@Field(key: "recoveryAttempts") var recoveryAttempts: Int
```

### `reports`

Cumulative number of reports submitted on user's posts.

``` swift
@Field(key: "reports") var reports: Int
```

### `tempQuarantineUntil`

If non-nil, the account has been handed a time out by a moderator. The account will have an effective access level of 'Quarantined' until the given time.
Quarantine generally means normal Read access but user canot post or modify any text or image content. The user's `accessLevel` field should not be
changed when applying a temp quarantine. This way if mods later decide to ban the user, the end of the temp quarantine won't reset the user's access level
(most likely to `.verified`).

``` swift
@Field(key: "tempQuarantineUntil") var tempQuarantineUntil: Date?
```

### `userImage`

The filename of the image for the user's profile picture.

``` swift
@Field(key: "userImage") var userImage: String?
```

### `about`

An optional bio or blurb or whatever.

``` swift
@OptionalField(key: "about") var about: String?
```

### `email`

An optional email address. Social media addresses, URLs, etc. should probably be
in `.about` or maybe `.message`.

``` swift
@OptionalField(key: "email") var email: String?
```

### `homeLocation`

An optional home city, country, planet...

``` swift
@OptionalField(key: "homeLocation") var homeLocation: String?
```

### `message`

An optional message to anybody viewing the profile. "I like turtles."

``` swift
@OptionalField(key: "message") var message: String?
```

### `preferredPronoun`

An optional preferred pronoun or form of address.

``` swift
@OptionalField(key: "preferredPronoun") var preferredPronoun: String?
```

### `roomNumber`

An optional cabin number.

``` swift
@OptionalField(key: "roomNumber") var roomNumber: String?
```

### `limitAccess`

Limits viewing this profile's info (except `.username` and `.displayName`, which are
always viewable) to logged-in users. Default is `false` (don't limit).

``` swift
@Field(key: "limitAccess") var limitAccess: Bool
```

### `lastReadAnnouncement`

Announcements are delivered globally, and their IDs are monotonically increasing Ints. This field tracks the most recent
announcement ID the user has read. Any announcements with IDs greater than this number are new, unseen by this user.

``` swift
@Field(key: "last_read_announcement") var lastReadAnnouncement: Int
```

### `twarrtMentions`

Every time someone posts a twarrt and @mentions this user, we increment the value in this user's twarrtMentions.
When the user views (technically:​ retrieves) their mentions, we se the twarrtMentionsViewed to equal twarrtMentions.
The difference between these two numbers is the number of mentions that this user hasn't seen.

``` swift
@Field(key: "twarrt_mentions") var twarrtMentions: Int
```

### `twarrtMentionsViewed`

``` swift
@Field(key: "twarrt_mentions_viewed") var twarrtMentionsViewed: Int
```

### `forumMentions`

Every time someone posts a forumPost and @mentions this user, we increment the value in this user's forumMentions.
When the user views (technically:​ retrieves) their mentions, we se the forumMentionsViewed to equal forumMentions.
The difference between these two numbers is the number of mentions that this user hasn't seen.

``` swift
@Field(key: "forum_mentions") var forumMentions: Int
```

### `forumMentionsViewed`

``` swift
@Field(key: "forum_mentions_viewed") var forumMentionsViewed: Int
```

### `actionGroup`

If the user is a Moderator and is handling user reports, this will be set to the actionGroup of the reports. In this case, all the reports in the group
are reporting on the same piece of content, and all have the same actionGroup. Any moderator actions the mod takes while handling reports
get set tot his UUID. When the reports are closed, this gets set to nil.

``` swift
@Field(key: "action_group") var actionGroup: UUID?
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

### `profileUpdatedAt`

Timestamp of the UserProfile's last update.

``` swift
@Field(key: "profileUpdatedAt") var profileUpdatedAt: Date
```

### `parent`

If a sub-account, the ID of the User to which this user is associated,
provisioned by `UsersController` handlers during creation.

``` swift
@OptionalParent(key: "parent") var parent: User?
```

### `twarrts`

The child `Barrels`s owned by the user.
The child `Twarrt`s created by the user.

``` swift
@Children(for: \.$author) var twarrts: [Twarrt]
```

### `twarrtLikes`

The sibling `Twarrt`s "liked" by the user.

``` swift
@Siblings(through: TwarrtLikes.self, from: \.$user, to: \.$twarrt) var twarrtLikes: [Twarrt]
```

### `forums`

The child `Forum`s created by the user.

``` swift
@Children(for: \.$creator) var forums: [Forum]
```

### `posts`

The child `ForumPost`s created by the user.

``` swift
@Children(for: \.$author) var posts: [ForumPost]
```

### `postLikes`

The sibling `ForumPost`s "liked" by the user.

``` swift
@Siblings(through: PostLikes.self, from: \.$user, to: \.$post) var postLikes: [ForumPost]
```

### `readForums`

The `ForumReaders` pivots contain read counts for each forum thread this user had viewed..

``` swift
@Siblings(through: ForumReaders.self, from: \.$user, to: \.$forum) var readForums: [Forum]
```

### `owned_fezzes`

The child `FriendlyFez` objects created by this user.

``` swift
@Children(for: \.$owner) var owned_fezzes: [FriendlyFez]
```

### `joined_fezzes`

The sibling `FriendlyFez` objects this user has joined.

``` swift
@Siblings(through: FezParticipant.self, from: \.$user, to: \.$fez) var joined_fezzes: [FriendlyFez]
```

### `edits`

The child `ProfileEdit` accountability records of this user.

``` swift
@Children(for: \.$user) var edits: [ProfileEdit]
```

### `notes`

The child `UserNote`s owned by the user.

``` swift
@Children(for: \.$author) var notes: [UserNote]
```

## Methods

### `verify(password:)`

``` swift
func verify(password: String) throws -> Bool 
```

### `getBookmarkBarrel(of:on:)`

Returns the `Barrel` of the given thype for the request's `User`, or nil
if none exists.

``` swift
func getBookmarkBarrel(of type: BarrelType, on req: Request) -> EventLoopFuture<Barrel?> 
```

#### Parameters

  - user: The user who owns the barrel.
  - req: The incoming `Request`, on whose event loop this must run.

#### Returns

`Barrel` of the required type, or `nil`.

### `hasBookmarked(_:on:)`

Returns whether a bookmarks barrel contains the provided integer ID value.

``` swift
func hasBookmarked(_ object: UserBookmarkable, on req: Request) -> EventLoopFuture<Bool> 
```

#### Parameters

  - value: The Int ID value being queried.
  - req: The incoming `Request`, on whose event loop this must run.

#### Returns

`Bool` true if the barrel contains the value, else false.

### `allAccountIDs(on:)`

Returns a list of IDs of all accounts associated with the `User`. If user is a primary
account (has no `.parentID`) it returns itself plus any sub-accounts. If user is a
sub-account, it determines its parent, then returns the parent and all sub-accounts.

``` swift
func allAccountIDs(on req: Request) -> EventLoopFuture<[UUID]> 
```

#### Parameters

  - req: The incoming request `Container`, which provides the `EventLoop` on which the query must be run.

#### Returns

`[UUID]` containing all the user's associated IDs.

### `parentAccount(on:)`

Returns the parent `User` of the user sending the request. If the requesting user has
no parent, the user itself is returned.

``` swift
func parentAccount(on req: Request) throws -> EventLoopFuture<User> 
```

#### Parameters

  - req: The incoming request `Container`, which provides reference to the sending user.

### `buildUserSearchString()`

``` swift
func buildUserSearchString() 
```

### `guardCanCreateContent(customErrorString:)`

Ensures that either the receiver can edit/delete other users' content (that is, they're a moderator), or that
they authored the content they're trying to modify/delete themselves, and still have rights to edit
their own content (that is, they aren't banned/quarantined).

``` swift
func guardCanCreateContent(customErrorString: String = "user cannot modify this content") throws 
```

### `guardCanModifyContent(_:customErrorString:)`

Ensures that either the receiver can edit/delete other users' content (that is, they're a moderator), or that
they authored the content they're trying to modify/delete themselves, and still have rights to edit
their own content (that is, they aren't banned/quarantined).

``` swift
func guardCanModifyContent<T: Reportable>(_ content: T, customErrorString: String = "user cannot modify this content") throws 
```

### `guardCanEditProfile(ofUser:customErrorString:)`

The receiver is the user performing the edit. `ofUser` may be nil if the reciever is editing their own profile. If it's a moderator editing another user's profile,
remember that the receiver is the moderator, and the user whose profile is being edited is the ofUser parameter.

``` swift
func guardCanEditProfile(ofUser profileOwner: User? = nil, customErrorString: String = "User cannot edit profile") throws 
```

This fn is very similar to `guardCanModifyContent()`; it's a separate function because profile editing is  likely to have different access requirements.
In particular we're likely to let unverified users edit their profile.
