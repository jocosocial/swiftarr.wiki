## User Controller Structs

### Basic Strucs, Used Everywhere

Struct | Notes
--- | ---
[[SeaMonkey]] | Returned by `Barrel`s as a unit representing a user.
[[UserHeader]] | Used to obtain a user's current header information (name and image) for attributed content.
[[UserSearch]] | Used to broad search for a user based on any of their name fields.
[[Paginator]] | Add-in sub-struct that indicates how another field of the parent struct is being chunked.
[[ErrorResponse]] | Structured error response type. 

### Accounts

Struct | Notes
--- | ---
[[AddedUserData]] | Used to return a newly created sub-account's ID and username.
[[CreatedUserData]] | Used to return a newly created account's ID, username and recovery key.
[[CurrentUserData]] | Used to obtain the current user's ID, username and logged-in status.
[[ProfilePublicData]] | Used to return a user's public profile contents. 
[[TokenStringData]] | Used to return a token string for use in HTTP Bearer Authentication.
[[UserCreateData]] | Used to create a new account or sub-account.
[[UserPasswordData]] | Used to change a user's password. 
[[UserProfileUploadData]] | Used to edit the current user's profile contents.
[[UserRecoveryData]] | Used to attempt to recover an account in a forgotten-password type scenario.
[[UserUsernameData]] | Used to change a user's username.
[[UserVerifyData]] | Used to verify (register) a created but `.unverified` primary account.


### Blocks, Barrels, Mutes, Notes, Alertwords, Mutewords

Struct | Notes
--- | ---
[[AlertKeywordData]] | Used to obtain the user's current list of alert keywords.
[[BarrelCreateData]] | Used to create a new user-owned `.seamonkey` or `.userWords` `Barrel`
[[BarrelData]] | Used to return the contents of a user-owned `.seamonkey` or `.userWords` `Barrel`
[[BarrelListData]] | Used to obtain a list of user-owned `Barrel` names and IDs.
[[BlockedUserData]] | Used to obtain the user's list of blocked users.
[[MuteKeywordData]] | Used to obtain the user's current list of keywords for muting public content.
[[MutedUserData]] | Used to obtain the user's list of muted users.
[[NoteCreateData]] | Used to create a `UserNote` when viewing a user's profile.
[[NoteData]] | Used to obtain the contents of a `UserNote`.

### Announcements, Themes

Struct | Notes
--- | ---
[[AnnouncementData]] | An announcement to display to all users. 
[[DailyThemeData]] | Used to return the day's theme.
[[DisabledFeature]] | A feature that has been turned off by the server.
[[UserNotificationData]] | Provides updates about server global state and the logged in user's notifications. 

### Twarrts

Struct | Notes
--- | ---
[[PostContentData]] | Used to create or update a `ForumPost` or `Twarrt`
[[TwarrtData]] | Used to return a `Twarrt`'s data.
[[TwarrtDetailData]] | Used to return a `Twarrt`'s data with full user `LikeType` info.

### Forums

Struct | Notes
--- | ---
[[CategoryData]] | Used to return the ID and title of a `Category`.
[[ForumCreateData]] | Used to create a new `Forum` thread.
[[ForumData]] | Used to return the contents of a `Forum`.
[[ForumListData]] | Used to return the ID, title and status of a `Forum`.
[[ForumSearchData]] | Used to return a (partial) list of forums along with the number of forums in the found set.
[[PostContentData]] | Used to create or update a `ForumPost` or `Twarrt`. 
[[PostData]] | Used to return a `ForumPost`'s data.
[[PostSearchData]] | Used to return info about a search for `ForumPost`s. 
[[PostDetailData]] | Used to return a `ForumPost`'s data with full user `LikeType` info.


### Fezzes

Struct | Notes
--- | ---
[[FezContentData]] | Used to create or update a `FriendlyFez`.
[[FezListData]] | Returns info about a bunch of fezzes (usually, ones the user is not a member of).
[[FezData]] | Used to return a `FriendlyFez`'s data.
[[FezData_MembersOnlyData]] | Sub-struct of `FezData`, only populated if the user is a member of the fez.
[[FezPostData]] | An individual post in a fez.

### Boardgames

Struct | Notes
--- | ---
[[BoardgameResponseData]] | Returns information about an array of Boardgames, with pagination info.
[[BoardgameData]] | Information on a single Boardgame.

### Other

Struct | Notes
--- | ---
[[EventData]] | Used to obtain an event's details.
[[ImageUploadData]] | Used to upload an image file or refer to an already-uploaded image.
[[ReportData]] | Used to submit a message with a `Report`.
[[ErrorResponse]] | All errors returned in HTTP responses use this structure.

## WebSocket Structs

These are structs sent by Swiftarr in open socket streams.

Socket | Struct | Notes
--- | --- | ---
Fez | [[SocketFezPostData]] | A new post occurred in the fez. Returns data usable to show the new post and who sent it.
Fez | [[SocketFezMemberChangeData]] | A user joined or left the fez. Returns data usable to update the member list.
Notification | [[SocketNotificationData]] | Something happened that changes the response values in the user's [[UserNotificationData]] struct. Returns data usable to create a system notification.

## Moderator Controller Structs

These structs are only used in API calls that require Moderator access. If your client isn't building a Moderation UI you hopefully won't need these.

Struct | Notes
--- | ---
[[FezEditLogData]]
[[FezModerationData]]
[[ForumEditLogData]]
[[ForumModerationData]]
[[ForumPostModerationData]]
[[ModeratorActionLogData]]
[[PostEditLogData]]
[[ProfileEditLogData]]
[[ProfileModerationData]]
[[ReportModerationData]]
[[TwarrtModerationData]]
[[UserModerationData]]

## Admin Controller Structs

These structs are only used by Admin methods.

Struct | Notes
--- | ---
[[AnnouncementCreateData]]
[[DailyThemeUploadData]]
[[EventsUpdateData]]
[[EventUpdateDifferenceData]]
[[RegistrationCodeStatsData]]
[[SettingsAppFeaturePair]]
[[SettingsAdminData]]
[[SettingsUpdateData]]