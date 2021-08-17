# UserController

The collection of `/api/v3/user/*` route endpoints and handler functions related
to a user's own data.

``` swift
struct UserController: APIRouteCollection 
```

Separating these from the endpoints related to users in general helps make for a
cleaner collection, since use of `User.parameter` in the paths here can be avoided
entirely.

## Inheritance

[`APIRouteCollection`](/swiftdocs/APIRouteCollection)

## Properties

### `userBarrelTypes`

The `BarrelType`s that a user may retrieve using endpoints in this controller.

``` swift
static let userBarrelTypes: [BarrelType] = [
        .keywordAlert,
        .keywordMute,
        .seamonkey,
        .userBlock,
        .userMute,
        .userWords
    ]
```

### `words`

An array of words used to generate random phrases.

``` swift
static let words: [String] = [
        "aboriginal", "accept", "account", "acoustic", "adaptable", "adorable",
        "afternoon", "agreeable", "airport", "alive", "alluring", "amazing",
        "amused", "announce", "applause", "appreciate", "approve", "aquatic",
        "arithmetic", "aromatic", "arrive", "aspiring", "attractive", "aunt",
        "auspicious", "awake", "balance", "basin", "bat", "bath", "bed", "bee",
        "befitting", "believe", "beneficial", "best", "bikes", "birds", "black",
        "blue", "blush", "boat", "book", "bottle", "bouncy", "brains", "brass",
        "brave", "bravo", "breezy", "brown", "brunch", "bubble", "business",
        "cabbage", "cactus", "cake", "calm", "camera", "capable", "card",
        "caring", "cats", "cause", "celery", "cheerful", "cheese", "cherry",
        "chess", "chicken", "circle", "clean", "clover", "club", "coach",
        "collect", "colorful", "comfortable", "complete", "connect",
        "conscious", "cooperative", "cows", "crayon", "cuddly", "cute", "daily",
        "dance", "dapper", "dashing", "dazzling", "debonair", "decisive",
        "delicate", "delicious", "delight", "delightful", "design", "dinner",
        "dinosaurs", "discovery", "dock", "doggo", "donkey", "drawer", "dress",
        "drink", "drum", "dry", "duck", "dynamic", "earth", "eggs", "eight",
        "elated", "elegant", "enchanted", "enchanting", "encourage", "enjoy",
        "enormous", "entertain", "enthusiastic", "equal", "escape", "excellent",
        "excite", "exciting", "exist", "expect", "expert", "exuberant", "fairy",
        "familiar", "fancy", "fantastic", "farm", "fascinating", "feeling",
        "fez", "first", "five", "fixed", "float", "flood", "flower", "fluffy",
        "food", "fork", "frequent", "friend", "friendly", "frog", "fruit",
        "future", "futuristic", "garrulous", "geese", "ghost", "giants",
        "gifted", "gigantic", "giraffe", "glib", "glorious", "gorgeous",
        "grape", "grass", "grateful", "gratuity", "gray", "green", "grin",
        "groovy", "guide", "guitar", "hair", "haircut", "hand", "handsomely",
        "happy", "harbor", "harmonious", "hat", "heal", "heat", "heavenly",
        "hilarious", "hobbies", "honey", "horse", "hospitable", "hottub", "hug",
        "humor", "humorous", "hungry", "illustrious", "impartial", "imported",
        "improve", "impulse", "incredible", "inform", "instruct", "instrument",
        "interesting", "internal", "introduce", "invincible", "island", "jazzy",
        "jellyfish", "joke", "jolly", "joyous", "kind", "kindhearted", "kiss",
        "kitteh", "knit", "knowledge", "ladybug", "lamp", "language", "laugh",
        "learn", "lettuce", "library", "light", "like", "liquid", "listen",
        "lively", "lizard", "love", "love", "loving", "lunch", "magenta",
        "magical", "magnificent", "mailbox", "majestic", "marvelous", "melodic",
        "milk", "mint", "mitten", "monkey", "morning", "moustache", "mouth",
        "mysterious", "neighborly", "nest", "nifty", "oatmeal", "obtainable",
        "ocean", "orange", "pancake", "panoramic", "pants", "partner", "party",
        "pastoral", "peaceful", "pencil", "perfect", "person", "pet", "pets",
        "pickle", "pie", "piquant", "pizza", "placid", "plants", "play",
        "playground", "pleasant", "pleasure", "port", "porter", "position",
        "possible", "potato", "precious", "print", "profuse", "public",
        "pupper", "purple", "puzzle", "quaint", "quartz", "queen", "quiet",
        "rabbit", "radiate", "rainstorm", "rainy", "reading", "real", "red",
        "reflective", "rejoice", "respect", "responsible", "rest", "rhyme",
        "ritzy", "robin", "romantic", "rose", "round", "route", "safe", "sail",
        "sand", "savory", "science", "scientific", "scintillating", "scrabble",
        "sea", "seal", "seashore", "serious", "share", "shiny", "ship",
        "silent", "silk", "silly", "sincere", "skillful", "sleep", "sleepy",
        "smile", "snail", "soak", "soft", "solid", "song", "songs", "soothe",
        "sophisticated", "soup", "sparkling", "special", "spectacular",
        "spiffy", "splendid", "spooky", "spoon", "square", "squeal", "squirrel",
        "starboard", "stimulating", "stitch", "story", "succeed", "sun",
        "superb", "supreme", "surprise", "swanky", "sweater", "sweet", "swim",
        "table", "talented", "tasty", "team", "teeth", "terrific", "thankful",
        "thirsty", "thoughtful", "three", "throne", "thumb", "tiara", "ticket",
        "tiger", "tomato", "toothbrush", "toothpaste", "trail", "train",
        "tranquil", "tree", "two", "ubiquitous", "umbrella", "underwear",
        "unite", "unpack", "upbeat", "vacation", "verdant", "verse",
        "victorious", "view", "violet", "volcano", "walk", "warm", "water",
        "weather", "week", "welcome", "whimsical", "whirl", "whispering",
        "white", "witty", "wolves", "wonder", "wonderful", "word", "writing",
        "yarn", "year", "yellow", "yummy", "zealous", "zebra", "zesty", "zippy",
        "zombie"
    ]
```

## Methods

### `registerRoutes(_:)`

Required. Registers routes to the incoming router.

``` swift
func registerRoutes(_ app: Application) throws 
```

### `createHandler(_:)`

`POST /api/v3/user/create`

``` swift
func createHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Creates a new `User` account and its associated `UserProfile`. If either fail, neither
is created, since we want to ensure that all accounts have profiles.

A `CreatedUserData` structure is returned on success, containing the new user's ID,
username and a generated recovery key.

> 

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `UserCreateData` struct containing the user's desired username and password.

#### Throws

400 error if the username is an invalid format. 409 errpr if the username is not available.

#### Returns

`CreatedUserData` containing the newly created user's ID, username, and a recovery key string.

### `verifyHandler(_:)`

`POST /api/v3/user/verify`

``` swift
func verifyHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Changes a `User.accessLevel` from `.unverified` to `.verified` on successful submission
of a registration code.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `UserVerifyData` struct containing a registration code.

#### Throws

400 error if the user is already verified or the registration code is not a valid one. 409 error if the registration code has already been allocated to another user.

#### Returns

HTTP status 200 on success.

### `imageHandler(_:)`

`POST /api/v3/user/image`

``` swift
func imageHandler(_ req: Request) throws -> EventLoopFuture<UploadedImageData> 
```

Sets the user's profile image to the file uploaded in the HTTP body.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `ImageUploadData` containg the filename and image file.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`UploadedImageData` containing the generated image identifier string.

### `imageRemoveHandler(_:)`

`POST /api/v3/user/image/remove`
`DELETE /api/v3/user/image`
`DELETE /api/v3/user/ID/image`&#9;&#9;&#9;&#9;// For moderators -- removes another user's image.

``` swift
func imageRemoveHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Removes the user's profile image from their `UserProfile`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

204 No Content on success.

### `profileHandler(_:)`

`GET /api/v3/user/profile`

``` swift
func profileHandler(_ req: Request) throws -> UserProfileData 
```

Retrieves the user's own profile data for editing, as a `UserProfileData` object.

This endpoint can be reached with either Basic or Bearer authenticaton, so that a user
can customize their profile even if they do not yet have their registration code.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

403 error if the user is banned. A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`UserProfileData` containing the editable properties of the profile.

### `profileUpdateHandler(_:)`

`POST /api/v3/user/profile`
`POST /api/v3/user/ID/profile` &#9;&#9;&#9;&#9;- for moderator use

``` swift
func profileUpdateHandler(_ req: Request) throws -> EventLoopFuture<UserProfileData> 
```

Updates the user's profile.

This endpoint can be reached with either Basic or Bearer authenticaton, so that a user
can customize their profile even if they do not yet have their registration code.

> 

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `UserProfileData` struct containing the editable properties of the profile.

#### Throws

403 error if the user is banned.

#### Returns

`UserProfileData` containing the updated editable properties of the profile.

### `whoamiHandler(_:)`

`GET /api/v3/user/whoami`

``` swift
func whoamiHandler(_ req: Request) throws -> EventLoopFuture<CurrentUserData> 
```

Returns the current user's `.id`, `.username` and whether they're currently logged in.

This endpoint can be reached with either Basic or Bearer authenticaton, and might be
useful in a multi-account environment to determine which account's credentials are
currently being used.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`CurrentUserData` containing the current user's ID, username and logged in status.

### `addHandler(_:)`

`POST /api/v3/user/add`

``` swift
func addHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Adds a new `User` sub-account to the current user.

An `AddedUserData` structure is returned on success, containing the new user's ID
and username.

> 

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `UserCreateData` struct containing the user's desired username and password.

#### Throws

400 error if the username is an invalid format or password is not at least 6 characters. 403 error if the user is banned or currently quarantined. 409 errpr if the username is not available.

#### Returns

`AddedUserData` containing the newly created user's ID and username.

### `alertwordsAddHandler(_:)`

`POST /api/v3/user/alertwords/add/STRING`

``` swift
func alertwordsAddHandler(_ req: Request) throws -> EventLoopFuture<AlertKeywordData> 
```

Adds a string to the user's "Alert Keywords" barrel.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`AlertKeywordData` containing the updated contents of the barrel.

### `alertwordsHandler(_:)`

`GET /api/v3/user/alertwords`

``` swift
func alertwordsHandler(_ req: Request) throws -> EventLoopFuture<AlertKeywordData> 
```

Returns a list of the user's current alert keywords in `AlertKeywordData` barrel
format.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`AlertKeywordData` containing the current alert keywords as an array of strings.

### `alertwordsRemoveHandler(_:)`

`POST /api/v3/user/alertwords/remove/STRING`

``` swift
func alertwordsRemoveHandler(_ req: Request) throws -> EventLoopFuture<AlertKeywordData> 
```

Removes a string from the user's "Alert Keywords" barrel.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`AlertKeywordData` containing the updated contents of the barrel.

### `barrelAddHandler(_:)`

`POST /api/v3/user/barrels/ID/add/STRING`

``` swift
func barrelAddHandler(_ req: Request) throws -> EventLoopFuture<BarrelData> 
```

Adds an item (either UUID or String) to the specified `Barrel`.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the barrel type is not supported by the endpoint. 403 error if the barrel is not owned by the user. 404 or 500 error if the specified ID value is invalid.

### `barrelHandler(_:)`

`GET /api/v3/user/barrels/ID`

``` swift
func barrelHandler(_ req: Request) throws -> EventLoopFuture<BarrelData> 
```

Returns the specified `Barrel`'s data as `BarrelData`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the barrel type is not supported by the endpoint. 403 error if the barrel is not owned by the user. 404 or 500 error if the specified ID value is invalid.

#### Returns

`BarrelData` containing the barrel's ID, name, and contents.

### `barrelRemoveHandler(_:)`

`POST /api/v3/user/barrels/ID/remove/STRING`

``` swift
func barrelRemoveHandler(_ req: Request) throws -> EventLoopFuture<BarrelData> 
```

Removes an item (either UUID or String) from the specified `Barrel`.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the barrel type is not supported by the endpoint. 403 error if the barrel is not owned by the user. 404 or 500 error if the specified ID value is invalid.

#### Returns

`BarrelData` containing the updated contents of the barrel.

### `barrelsHandler(_:)`

`GET /api/v3/user/barrels`

``` swift
func barrelsHandler(_ req: Request) throws -> EventLoopFuture<[BarrelListData]> 
```

Returns a list of all the user's barrels.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[BarrelListData]` containing the barrel IDs and names.

### `blocksHandler(_:)`

`GET /api/v3/user/blocks`

``` swift
func blocksHandler(_ req: Request) throws -> EventLoopFuture<BlockedUserData> 
```

Returns a list of the user's currently blocked users in `BlockedUserData` format.
If the user is a sub-account, the parent user's blocks are returned.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`BlockedUserData` containing the currently blocked users as an array of `SeaMonkey`.

### `createBarrelHandler(_:)`

`POST /api/v3/user/barrel`

``` swift
func createBarrelHandler(_ req: Request) throws -> EventLoopFuture<Response> 
```

Creates a new user-owned `Barrel` based on the contents of the supplied
`BarrelCreateData`.

The `BarrelCreateData` must contain a `.name`, the other two fields are optional. If
seeding the barrel with UUIDs, only the `.uuidList` should be present. If seeding the
barrel with strings, only the `.stringList` should be present. If neither are provided,
the barrel is created as a UUID barrel of type `.seamonkey`.

> 

The returned `BarrelData` struct will always contain the barrel's name and an
initialzed array of `SeaMonkey` (it will be empty if no seed UUIDs were supplied). If
the barrel is of type `.userWords`, a `.stringList` value will also be returned. The
presence or non-presence of this value is the client's cue as to what type of barrel
this is.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `BarrelCreateData` struct containing the barrel name and any seed UUIDs or seed string array.

#### Returns

`BarrelData` containing the newly created barrel's data contents.

### `deleteBarrelHandler(_:)`

`POST /api/v3/user/barrels/ID/delete`

``` swift
func deleteBarrelHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Deletes the specified `Barrel`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the barrel type is not supported by the endpoint. 403 error if the barrel is not owned by the user. 404 or 500 error if the specified ID value is invalid.

### `mutesHandler(_:)`

`GET /api/v3/user/mutes`

``` swift
func mutesHandler(_ req: Request) throws -> EventLoopFuture<MutedUserData> 
```

Returns a list of the user's currently muted users in `MutedUserData` format.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`MutedUserData` containing the currently muted users as an array of `SeaMonkey`.

### `mutewordsAddHandler(_:)`

`POST /api/v3/user/mutewords/add/STRING`

``` swift
func mutewordsAddHandler(_ req: Request) throws -> EventLoopFuture<MuteKeywordData> 
```

Adds a string to the user's "Muted Keywords" barrel.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`MuteKeywordData` containing the updated contents of the barrel.

### `mutewordsHandler(_:)`

`GET /api/v3/user/mutewords`

``` swift
func mutewordsHandler(_ req: Request) throws -> EventLoopFuture<MuteKeywordData> 
```

Returns a list of the user's currently muted keywords in named-list `MutedKeywordData`
format.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`MuteKeywordData` containing the current muting keywords as an array of strings.

### `mutewordsRemoveHandler(_:)`

`POST /api/v3/user/mutewords/remove/STRING`

``` swift
func mutewordsRemoveHandler(_ req: Request) throws -> EventLoopFuture<MuteKeywordData> 
```

Removes a string from the user's "Muted Keywords" barrel.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`MuteKeywordData` containing the updated contents of the barrel.

### `notesHandler(_:)`

`GET /api/v3/user/notes`

``` swift
func notesHandler(_ req: Request) throws -> EventLoopFuture<[NoteData]> 
```

Retrieves all `UserNote`s owned by the current user, as an array of `NoteData` objects.

The `NoteData` object is intended to be display friendly, including fields for
potential sorting, the ID of the profile which can be linked to, and the profile's user
in the familiar .displayedName format. The .noteID is included as well to support
editing of notes outside of a profile-viewing context.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

A 5xx response should be reported as a likely bug, please and thank you.

#### Returns

`[NoteData]` containing all of the user's notes.

### `renameBarrelHandler(_:)`

`POST /api/v3/user/barrels/ID/rename/STRING`

``` swift
func renameBarrelHandler(_ req: Request) throws -> EventLoopFuture<BarrelData> 
```

Renames the specified `Barrel`.

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

400 error if the barrel type is not supported by the endpoint. 403 error if the barrel is not owned by the user. 404 or 500 error if the specified ID value is invalid.

#### Returns

`BarrelData` containing the updated barrel data.

### `passwordHandler(_:)`

`POST /api/v3/user/password`

``` swift
func passwordHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Updates a user's password to the supplied value, encrypted.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `UserPasswordData` struct containing the user's desired password.

#### Throws

400 error if the supplied password is not at least 6 characters. 403 error if the user is a `.client`.

#### Returns

201 Created on success.

### `seamonkeyBarrelsHandler(_:)`

`GET /api/v3/user/barrels/seamonkey`

``` swift
func seamonkeyBarrelsHandler(_ req: Request) throws -> EventLoopFuture<[BarrelListData]> 
```

Returns a list of all the user's `.seamonkey` type barrels.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Returns

`[BarrelListData]` containing the barrel IDs and names.

### `usernameHandler(_:)`

`POST /api/v3/user/username`
`POST /api/v3/user/ID/username`&#9;&#9;&#9;&#9;-- moderator use

``` swift
func usernameHandler(_ req: Request) throws -> EventLoopFuture<HTTPStatus> 
```

Changes a user's username to the supplied value, if possible.

> 

#### Parameters

  - req: The incoming `Request`, provided automatically.
  - data: `UserUsernameData` containing the user's desired new username.

#### Throws

400 error if the username is an invalid format. 403 error if the user is a `.client`. 409 errpr if the username is not available.

#### Returns

201 Created on success.

### `createDefaultBarrels(for:on:)`

Create the default `Barrel`s for a user:​ blocked users, muted users, alert keywords and
muted keywords. A `.userBlock` barrel is only created for primary accounts; a sub-account
is covered by its parent's block list.

``` swift
func createDefaultBarrels(for user: User, on db: Database) -> EventLoopFuture<Void> 
```

#### Parameters

  - user: The owning `User` of the default barrels.
  - req: The incoming request `Container` of the calling handler.

#### Returns

Void.

### `generateRecoveryKey(on:)`

Generates a recovery key of 3 words randomly chosen from `words` array.

``` swift
static func generateRecoveryKey(on req: Request) throws -> EventLoopFuture<String> 
```

#### Parameters

  - req: The incoming `Request`, provided automatically.

#### Throws

500 error if the randomizer fails.

#### Returns

A recoveryKey string.
