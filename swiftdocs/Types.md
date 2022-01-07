# Types

  - [EventModification](https://github.com/challfry/swiftarr/wiki/EventModification)
  - [SwiftarrClientApp](https://github.com/challfry/swiftarr/wiki/SwiftarrClientApp):
    Names of clients that consume the Swiftarr client API. Used in the `SettingsAppFeaturePair` struct.
    Clients: Be sure to anticipate server values not listed here.
  - [SwiftarrFeature](https://github.com/challfry/swiftarr/wiki/SwiftarrFeature):
    Functional areas of the Swiftarr API. Used in the `SettingsAppFeaturePair` struct.
    Clients: Be sure to anticipate server values not listed here.
  - [BarrelType](https://github.com/challfry/swiftarr/wiki/BarrelType):
    The type of `Barrel`.
  - [EventType](https://github.com/challfry/swiftarr/wiki/EventType):
    The type of `Event`.
  - [FezType](https://github.com/challfry/swiftarr/wiki/FezType):
    The type of `FriendlyFez`.
  - [LikeType](https://github.com/challfry/swiftarr/wiki/LikeType):
    The type of "like" reaction that a user can apply to a `ForumPost` or `Twarrt`.
    Only positive reactions are provided in `swiftarr`.
  - [ModeratorActionType](https://github.com/challfry/swiftarr/wiki/ModeratorActionType):
    Describes the type of action a moderator took. This enum is used both in the ModeratorAction Model, and in several Moderation DTOs.
    Be careful when modifying this. Not all ModeratorActionTypes are applicable to all ReportTypes.
  - [NotificationType](https://github.com/challfry/swiftarr/wiki/NotificationType):
    A type of event that can change the value of the global notification handler's [[UserNotificationData]] result.
  - [ReportType](https://github.com/challfry/swiftarr/wiki/ReportType):
    The type of entity being reported in a `Report`.
  - [ContentModerationStatus](https://github.com/challfry/swiftarr/wiki/ContentModerationStatus):
    Moderation status of a piece of reportable content.
    This enum is used both in Models and in data transfer objects in the API. Be very careful about renaming enum cases or customizing case strings.
  - [SocketNotificationData.NotificationTypeData](https://github.com/challfry/swiftarr/wiki/SocketNotificationData_NotificationTypeData)
  - [UserAccessLevel](https://github.com/challfry/swiftarr/wiki/UserAccessLevel):
    All API endpoints are protected by a minimum user access level.
    This `enum` structure MUST match the values in `CreateCustomEnums` in SchemaCreation.swift
    as this enum is part of the database schema. This enum is also sent out in several Data Transfer Object types.
    Think very carefully about modifying these values.
  - [AdminController](https://github.com/challfry/swiftarr/wiki/AdminController):
    The collection of `/api/v3/admin` route endpoints and handler functions related to admin tasks.
  - [AlertController](https://github.com/challfry/swiftarr/wiki/AlertController):
    The collection of alert endpoints, with routes for:
    \- getting server time,,
    \- getting public address-style announcements,,
    \- getting notifications on alertwords,
    \- getting notificaitons on incoming Fez messages.
  - [AuthController](https://github.com/challfry/swiftarr/wiki/AuthController):
    The collection of `/api/v3/auth/*` route endpoints and handler functions related
    to authentication.
  - [BoardgameController](https://github.com/challfry/swiftarr/wiki/BoardgameController):
    Methods for accessing the list of boardgames available in the onboard Games Library.
  - [ClientController](https://github.com/challfry/swiftarr/wiki/ClientController):
    The collection of `/api/v3/client/*` route endpoints and handler functions that provide
    bulk retrieval services for registered API clients.
  - [EventController](https://github.com/challfry/swiftarr/wiki/EventController):
    The collection of `/api/v3/events/*` route endpoints and handler functions related
    to the event schedule.
  - [FezController](https://github.com/challfry/swiftarr/wiki/FezController):
    The collection of /api/v3/fez/\* route endpoints and handler functions related
    to FriendlyFez/LFG barrels.
  - [ForumController](https://github.com/challfry/swiftarr/wiki/ForumController):
    The collection of `/api/v3/forum/*` route endpoints and handler functions related
    to forums.
  - [ImageController](https://github.com/challfry/swiftarr/wiki/ImageController)
  - [Xoshiro](https://github.com/challfry/swiftarr/wiki/Xoshiro):
    Random number generator that can be initialized with a seed value.
    Copied from https://github.com/mattgallagher/CwlUtils/blob/master/Sources/CwlUtils/CwlRandom.swift
  - [KaraokeController](https://github.com/challfry/swiftarr/wiki/KaraokeController):
    Methods for accessing the list of boardgames available in the onboard Games Library.
  - [ModerationController](https://github.com/challfry/swiftarr/wiki/ModerationController):
    The collection of `/api/v3/mod/` route endpoints and handler functions related to moderation tasks.
  - [AnnouncementCreateData](https://github.com/challfry/swiftarr/wiki/AnnouncementCreateData):
    structs in this file should only be used by Admin APIs, that is: API calls that require administrator access.
    For admins to create and edit Annoucements.
  - [DailyThemeUploadData](https://github.com/challfry/swiftarr/wiki/DailyThemeUploadData):
    For admins to upload new daily themes, or edit existing ones.
  - [EventsUpdateData](https://github.com/challfry/swiftarr/wiki/EventsUpdateData):
    Used to update the `Event` database.
  - [EventUpdateDifferenceData](https://github.com/challfry/swiftarr/wiki/EventUpdateDifferenceData):
    Used to validate changes to the `Event` database. This public struct shows the differrences between the current schedule and the
    (already uploaded but not processed) updated schedule. Event identity is based on the `uid` field--two events with the same
    `uid` are the same event, and if they show different times, we conclude the event's time changed. Two events with different `uid`s
    are different events, even if all other fields are exactly the same.
  - [RegistrationCodeStatsData](https://github.com/challfry/swiftarr/wiki/RegistrationCodeStatsData):
    Returns general info about registration codes.
  - [SettingsAppFeaturePair](https://github.com/challfry/swiftarr/wiki/SettingsAppFeaturePair):
    Used to enable/disable features. A featurePair with name: "kraken" and feature: "schedule" indicates the Schedule feature of the Kraken app.
    When the server indicates this app:feature pair is disabled, the client app should not show the feature to users, and should avoid calling API calls
    related to that feature. Either the app or feature field could be 'all'.
  - [SettingsAdminData](https://github.com/challfry/swiftarr/wiki/SettingsAdminData):
    Used to return the current `Settings` values. Doesn't update everything--some values aren't meant to be updated live, and others are
  - [SettingsUpdateData](https://github.com/challfry/swiftarr/wiki/SettingsUpdateData):
    Used to update the `Settings` values. Doesn't update everything--some values aren't meant to be updated live. The updated values are saved so
    that they'll persist through app launches. Any optional values set to nil are not used to update Settings values.
  - [AddedUserData](https://github.com/challfry/swiftarr/wiki/AddedUserData):
    Used to return a newly created sub-account's ID and username.
  - [AlertKeywordData](https://github.com/challfry/swiftarr/wiki/AlertKeywordData):
    Used to obtain the user's current list of alert keywords.
  - [AnnouncementData](https://github.com/challfry/swiftarr/wiki/AnnouncementData):
    An announcement to display to all users.
  - [BarrelCreateData](https://github.com/challfry/swiftarr/wiki/BarrelCreateData):
    Used to create a new user-owned `.seamonkey` or `.userWords` `Barrel`.
  - [BarrelData](https://github.com/challfry/swiftarr/wiki/BarrelData):
    Used to return the contents of a user-owned `.seamonkey` or `.userWords` `Barrel`.
  - [BarrelListData](https://github.com/challfry/swiftarr/wiki/BarrelListData):
    Used to obtain a list of user-owned `Barrel` names and IDs.
  - [BlockedUserData](https://github.com/challfry/swiftarr/wiki/BlockedUserData):
    Used to obtain the user's list of blocked users.
  - [BoardgameResponseData](https://github.com/challfry/swiftarr/wiki/BoardgameResponseData):
    Wraps an array of `BoardgameData` with info needed to paginate the result set.
  - [BoardgameData](https://github.com/challfry/swiftarr/wiki/BoardgameData):
    Used to obtain a list of board games.
  - [CategoryData](https://github.com/challfry/swiftarr/wiki/CategoryData):
    Used to return the ID and title of a `Category`.
  - [CreatedUserData](https://github.com/challfry/swiftarr/wiki/CreatedUserData):
    Used to return a newly created account's ID, username and recovery key.
  - [CurrentUserData](https://github.com/challfry/swiftarr/wiki/CurrentUserData):
    Used to obtain the current user's ID, username and logged-in status.
  - [DailyThemeData](https://github.com/challfry/swiftarr/wiki/DailyThemeData):
    Used to return the day's theme.
  - [DisabledFeature](https://github.com/challfry/swiftarr/wiki/DisabledFeature):
    A feature that has been turned off by the server. If the `appName` is `all`, the indicated `featureName` is disabled at the API level for
    this feature and all relevant endpoints will return errors. For any other value of appName, the API still works, but the indicated client apps should
    not allow the feature to be accessed. The goal is to be able to disable code that is impacting server stability or performance without shutting down
    the server entirely or disallowing specific clients entirely.
  - [ErrorResponse](https://github.com/challfry/swiftarr/wiki/ErrorResponse):
    All errors returned in HTTP responses use this structure.
  - [EventData](https://github.com/challfry/swiftarr/wiki/EventData):
    Used to obtain an event's details.
  - [FezContentData](https://github.com/challfry/swiftarr/wiki/FezContentData):
    Used to create or update a `FriendlyFez`.
  - [FezListData](https://github.com/challfry/swiftarr/wiki/FezListData):
    Used to return data on a group of `FriendlyFez` objects.
  - [FezData](https://github.com/challfry/swiftarr/wiki/FezData):
    Used to return a `FriendlyFez`'s data.
  - [FezData.MembersOnlyData](https://github.com/challfry/swiftarr/wiki/FezData_MembersOnlyData):
    FezData.MembersOnlyData returns data only available to participants in a Fez.
  - [FezPostData](https://github.com/challfry/swiftarr/wiki/FezPostData):
    Used to return a `FezPost`'s data.
  - [ForumCreateData](https://github.com/challfry/swiftarr/wiki/ForumCreateData):
    Used to create a new `Forum`.
  - [ForumData](https://github.com/challfry/swiftarr/wiki/ForumData):
    Used to return the contents of a `Forum`.
  - [ForumListData](https://github.com/challfry/swiftarr/wiki/ForumListData):
    Used to return the ID, title and status of a `Forum`.
  - [ForumSearchData](https://github.com/challfry/swiftarr/wiki/ForumSearchData):
    Used to return a (partial) list of forums along with the number of forums in the found set. Similar to CategoryData, but the
    forums need not be from the same category. Instead, this returns forums that match a common attribute acoss all categores.
  - [ImageUploadData](https://github.com/challfry/swiftarr/wiki/ImageUploadData):
    Used to upload an image file or refer to an already-uploaded image. Either `filename` or `image` should always be set.
    If both are set, `filename` is ignored and `image` is processed and saved with a new name. A more Swift-y way to do this
    would be an Enum with associated values, except Codable support becomes a pain and makes it difficult to understand
    what the equivalent JSON struct will look like.
  - [KaraokeSongResponseData](https://github.com/challfry/swiftarr/wiki/KaraokeSongResponseData):
    Wraps an array of `KaraokeSongData` with information for pagination.
    `KaraokeSongData` returns data about a single song.
  - [KaraokeSongData](https://github.com/challfry/swiftarr/wiki/KaraokeSongData):
    Returns information about a song in the Karaoke Song Library.
  - [KaraokePerformedSongsData](https://github.com/challfry/swiftarr/wiki/KaraokePerformedSongsData):
    Returns information about songs that have been performed in the Karaoke Lounge onboard.
  - [MuteKeywordData](https://github.com/challfry/swiftarr/wiki/MuteKeywordData):
    Used to obtain the user's current list of keywords for muting public content.
  - [MutedUserData](https://github.com/challfry/swiftarr/wiki/MutedUserData):
    Used to obtain the user's list of muted users.
  - [NoteCreateData](https://github.com/challfry/swiftarr/wiki/NoteCreateData):
    Used to create a `UserNote` when viewing a user's profile. Also used to create a Karaoke song log entry.
  - [NoteData](https://github.com/challfry/swiftarr/wiki/NoteData):
    Used to obtain the contents of a `UserNote` for display in a non-profile-viewing context.
  - [Paginator](https://github.com/challfry/swiftarr/wiki/Paginator):
    Composes into other structs to add pagination.
  - [PostContentData](https://github.com/challfry/swiftarr/wiki/PostContentData):
    Used to create or update a `ForumPost`, `Twarrt`, or `FezPost`.
  - [PostData](https://github.com/challfry/swiftarr/wiki/PostData):
    Used to return a `ForumPost`'s data.
  - [PostSearchData](https://github.com/challfry/swiftarr/wiki/PostSearchData):
    Used to return info about a search for `ForumPost`s. Like forums, this returns an array of `PostData.`
    However, this gives the results of a search for posts across all the forums.
  - [PostDetailData](https://github.com/challfry/swiftarr/wiki/PostDetailData):
    Used to return a `ForumPost`'s data with full user `LikeType` info.
  - [ProfilePublicData](https://github.com/challfry/swiftarr/wiki/ProfilePublicData):
    Used to return a user's public profile contents. For viewing/editing a user's own profile, see `UserProfileData`.
  - [ReportData](https://github.com/challfry/swiftarr/wiki/ReportData):
    Used to submit a message with a `Report`.
  - [TokenStringData](https://github.com/challfry/swiftarr/wiki/TokenStringData):
    Used to return a token string for use in HTTP Bearer Authentication.
  - [TwarrtData](https://github.com/challfry/swiftarr/wiki/TwarrtData):
    Used to return a `Twarrt`'s data.
  - [TwarrtDetailData](https://github.com/challfry/swiftarr/wiki/TwarrtDetailData):
    Used to return a `Twarrt`'s data with full user `LikeType` info.
  - [UserAuthorizedToCreateKaraokeLogs](https://github.com/challfry/swiftarr/wiki/UserAuthorizedToCreateKaraokeLogs):
    A bool, wrapped in a struct. Used for the results of user capability queries.
  - [UserCreateData](https://github.com/challfry/swiftarr/wiki/UserCreateData):
    Used to create a new account or sub-account.
  - [UserHeader](https://github.com/challfry/swiftarr/wiki/UserHeader):
    Used to obtain a user's current header information (name and image) for attributed content.
  - [UserNotificationAlertwordData](https://github.com/challfry/swiftarr/wiki/UserNotificationAlertwordData):
    Returns status about a single Alertword, for either Twarrts of ForumPost hits on that word.
    Used inside UserNotificationData.
  - [UserNotificationData](https://github.com/challfry/swiftarr/wiki/UserNotificationData):
    Provides updates about server global state and the logged in user's notifications.
    `userNotificationHandler()` is intended to be called frequently by clients (I mean, don't call it once a second).
  - [UserPasswordData](https://github.com/challfry/swiftarr/wiki/UserPasswordData):
    Used to change a user's password. Even when already logged in, users need to provide their current password to set a new password.
  - [UserProfileUploadData](https://github.com/challfry/swiftarr/wiki/UserProfileUploadData):
    Used to edit the current user's profile contents. For profile data on users, see `ProfilePublicData`.
  - [UserRecoveryData](https://github.com/challfry/swiftarr/wiki/UserRecoveryData):
    Used to attempt to recover an account in a forgotten-password type scenario.
  - [UserSearch](https://github.com/challfry/swiftarr/wiki/UserSearch):
    Used to broad search for a user based on any of their name fields.
  - [UserUsernameData](https://github.com/challfry/swiftarr/wiki/UserUsernameData):
    Used to change a user's username.
  - [UserVerifyData](https://github.com/challfry/swiftarr/wiki/UserVerifyData):
    Used to verify (register) a created but `.unverified` primary account.
  - [FezEditLogData](https://github.com/challfry/swiftarr/wiki/FezEditLogData):
    Used to return `FriendlyFezEdit` data for moderators. The only primary data an edit stores is the title, info, and location text fields.
  - [FezModerationData](https://github.com/challfry/swiftarr/wiki/FezModerationData):
    Used to return data a moderator needs to moderate a fez.
  - [FezPostModerationData](https://github.com/challfry/swiftarr/wiki/FezPostModerationData):
    Used to return data a moderator needs to moderate a fez post.
  - [ForumEditLogData](https://github.com/challfry/swiftarr/wiki/ForumEditLogData):
    Used to return `ForumEdit` data for moderators. ForumEdit only stores the title and category the forum had before the edit.
  - [ForumModerationData](https://github.com/challfry/swiftarr/wiki/ForumModerationData):
    Used to return data a moderator needs to moderate a forum.
  - [ForumPostModerationData](https://github.com/challfry/swiftarr/wiki/ForumPostModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [ModeratorActionLogData](https://github.com/challfry/swiftarr/wiki/ModeratorActionLogData):
    Returns data about an instance of a moderator using their mod powers to edit/delete a user's content, edit a user's profile fields, or change a user's privledges.
  - [PostEditLogData](https://github.com/challfry/swiftarr/wiki/PostEditLogData):
    Used to return a `TwarrtEdit` or `ForumPost`'s data for moderators. The two models use the same data structure, as all the fields happen to be the same.
  - [ProfileEditLogData](https://github.com/challfry/swiftarr/wiki/ProfileEditLogData):
    Used to return data moderators need to view previous edits a user made to their profile.
    This structure will have either the `profileData` or `profileImage` field populated.
    An array of these stucts is placed inside `ProfileModerationData`.
  - [ProfileModerationData](https://github.com/challfry/swiftarr/wiki/ProfileModerationData):
    Used to return data moderators need to evaluate a user's profile. Shows the user's current profile values, past edits, reports made against
    the profile, and the user's profile moderationStatus.
  - [ReportModerationData](https://github.com/challfry/swiftarr/wiki/ReportModerationData):
    Used to return data about `Report`s submitted by users. Only Moderators and above have access.
  - [TwarrtModerationData](https://github.com/challfry/swiftarr/wiki/TwarrtModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [UserModerationData](https://github.com/challfry/swiftarr/wiki/UserModerationData):
    Used to return data a moderator needs to moderate a user.
  - [SocketFezPostData](https://github.com/challfry/swiftarr/wiki/SocketFezPostData):
    FezPostData, modified to be easier for sockets.
  - [SocketFezMemberChangeData](https://github.com/challfry/swiftarr/wiki/SocketFezMemberChangeData):
    Informs Fez WebSocket clients of a change in Fez membership.
  - [SocketNotificationData](https://github.com/challfry/swiftarr/wiki/SocketNotificationData):
    Informs Notification WebSocket clients of a new notification.
  - [TestController](https://github.com/challfry/swiftarr/wiki/TestController):
    The collection of `/api/v3/test/*` route endpoints and handler functions for unit
    testing and benchmarking purposes.
  - [TwarrtQueryOptions](https://github.com/challfry/swiftarr/wiki/TwarrtQueryOptions)
  - [TwitarrController](https://github.com/challfry/swiftarr/wiki/TwitarrController):
    The collection of `/api/v3/twitarr/*` route endpoint and handler functions related
    to the twit-arr stream.
  - [UserController](https://github.com/challfry/swiftarr/wiki/UserController):
    The collection of `/api/v3/user/*` route endpoints and handler functions related
    to a user's own data.
  - [UsersController](https://github.com/challfry/swiftarr/wiki/UsersController):
    The collection of `/api/v3/user/*` route endpoints and handler functions related
    to a user's own data.

# Global Functions

  - [usernameValidations(username:)](https://github.com/challfry/swiftarr/wiki/usernameValidations\(username_\)):
    Three differernt POST structs contain username fields; this fn exists to ensure they all validate the username the same way. This fn is designed to return a list
    of validation failure strings--if it returns an empty array the username is valid.
