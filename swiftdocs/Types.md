# Types

  - [EventModification](/EventModification)
  - [SwiftarrClientApp](/SwiftarrClientApp):
    Names of clients that consume the Swiftarr client API. Used in the `SettingsAppFeaturePair` struct.
    Clients: Be sure to anticipate server values not listed here.
  - [SwiftarrFeature](/SwiftarrFeature):
    Functional areas of the Swiftarr API. Used in the `SettingsAppFeaturePair` struct.
    Clients: Be sure to anticipate server values not listed here.
  - [BarrelType](/BarrelType):
    The type of `Barrel`.
  - [EventType](/EventType):
    The type of `Event`.
  - [FezType](/FezType):
    The type of `FriendlyFez`.
  - [LikeType](/LikeType):
    The type of "like" reaction that a user can apply to a `ForumPost` or `Twarrt`.
    Only positive reactions are provided in `swiftarr`.
  - [ModeratorActionType](/ModeratorActionType):
    Describes the type of action a moderator took. This enum is used both in the ModeratorAction Model, and in several Moderation DTOs.
    Be careful when modifying this. Not all ModeratorActionTypes are applicable to all ReportTypes.
  - [ReportType](/ReportType):
    The type of entity being reported in a `Report`.
  - [ContentModerationStatus](/ContentModerationStatus):
    Moderation status of a piece of reportable content.
    This enum is used both in Models and in data transfer objects in the API. Be very careful about renaming enum cases or customizing case strings.
  - [UserAccessLevel](/UserAccessLevel):
    All API endpoints are protected by a minimum user access level.
    This `enum` structure MUST match the values in `CreateCustomEnums` in SchemaCreation.swift
    as this enum is part of the database schema. This enum is also sent out in several Data Transfer Object types.
    Think very carefully about modifying these values.
  - [AdminController](/AdminController):
    The collection of `/api/v3/admin` route endpoints and handler functions related to admin tasks.
  - [AlertController](/AlertController):
    The collection of alert endpoints, with routes for:
    \- getting server time,,
    \- getting public address-style announcements,,
    \- getting notifications on alertwords,
    \- getting notificaitons on incoming Fez messages.
  - [AuthController](/AuthController):
    The collection of `/api/v3/auth/*` route endpoints and handler functions related
    to authentication.
  - [ClientController](/ClientController):
    The collection of `/api/v3/client/*` route endpoints and handler functions that provide
    bulk retrieval services for registered API clients.
  - [EventController](/EventController):
    The collection of `/api/v3/events/*` route endpoints and handler functions related
    to the event schedule.
  - [FezController](/FezController):
    The collection of /api/v3/fez/\* route endpoints and handler functions related
    to FriendlyFez/LFG barrels.
  - [ForumController](/ForumController):
    The collection of `/api/v3/forum/*` route endpoints and handler functions related
    to forums.
  - [ImageController](/ImageController)
  - [Xoshiro](/Xoshiro):
    Random number generator that can be initialized with a seed value.
    Copied from https://github.com/mattgallagher/CwlUtils/blob/master/Sources/CwlUtils/CwlRandom.swift
  - [ModerationController](/ModerationController):
    The collection of `/api/v3/mod/` route endpoints and handler functions related to moderation tasks.
  - [AnnouncementCreateData](/AnnouncementCreateData):
    structs in this file should only be used by Admin APIs, that is: API calls that require administrator access.
    For admins to create and edit Annoucements.
  - [DailyThemeUploadData](/DailyThemeUploadData):
    For admins to upload new daily themes, or edit existing ones.
  - [EventsUpdateData](/EventsUpdateData):
    Used to update the `Event` database.
  - [EventUpdateDifferenceData](/EventUpdateDifferenceData):
    Used to validate changes to the `Event` database. This public struct shows the differrences between the current schedule and the
    (already uploaded but not processed) updated schedule. Event identity is based on the `uid` field--two events with the same
    `uid` are the same event, and if they show different times, we conclude the event's time changed. Two events with different `uid`s
    are different events, even if all other fields are exactly the same.
  - [SettingsAppFeaturePair](/SettingsAppFeaturePair):
    Used to enable/disable features. A featurePair with name: "kraken" and feature: "schedule" indicates the Schedule feature of the Kraken app.
    When the server indicates this app:feature pair is disabled, the client app should not show the feature to users, and should avoid calling API calls
    related to that feature. Either the app or feature field could be 'all'.
  - [SettingsAdminData](/SettingsAdminData):
    Used to return the current `Settings` values. Doesn't update everything--some values aren't meant to be updated live, and others are
  - [SettingsUpdateData](/SettingsUpdateData):
    Used to update the `Settings` values. Doesn't update everything--some values aren't meant to be updated live. The updated values are saved so
    that they'll persist through app launches. Any optional values set to nil are not used to update Settings values.
  - [AddedUserData](/AddedUserData):
    Used to return a newly created sub-account's ID and username.
  - [AlertKeywordData](/AlertKeywordData):
    Used to obtain the user's current list of alert keywords.
  - [AnnouncementData](/AnnouncementData):
    An announcement to display to all users.
  - [BarrelCreateData](/BarrelCreateData):
    Used to create a new user-owned `.seamonkey` or `.userWords` `Barrel`.
  - [BarrelData](/BarrelData):
    Used to return the contents of a user-owned `.seamonkey` or `.userWords` `Barrel`.
  - [BarrelListData](/BarrelListData):
    Used to obtain a list of user-owned `Barrel` names and IDs.
  - [BlockedUserData](/BlockedUserData):
    Used to obtain the user's list of blocked users.
  - [CategoryData](/CategoryData):
    Used to return the ID and title of a `Category`.
  - [CreatedUserData](/CreatedUserData):
    Used to return a newly created account's ID, username and recovery key.
  - [CurrentUserData](/CurrentUserData):
    Used to obtain the current user's ID, username and logged-in status.
  - [DailyThemeData](/DailyThemeData):
    Used to return the day's theme.
  - [DisabledFeature](/DisabledFeature):
    A feature that has been turned off by the server. If the `appName` is `all`, the indicated `featureName` is disabled at the API level for
    this feature and all relevant endpoints will return errors. For any other value of appName, the API still works, but the indicated client apps should
    not allow the feature to be accessed. The goal is to be able to disable code that is impacting server stability or performance without shutting down
    the server entirely or disallowing specific clients entirely.
  - [ErrorResponse](/ErrorResponse):
    All errors returned in HTTP responses use this structure.
  - [EventData](/EventData):
    Used to obtain an event's details.
  - [FezContentData](/FezContentData):
    Used to create or update a `FriendlyFez`.
  - [FezData](/FezData):
    Used to return a `FriendlyFez`'s data.
  - [FezData.MembersOnlyData](/FezData_MembersOnlyData):
    FezData.MembersOnlyData returns data only available to participants in a Fez.
  - [FezPostData](/FezPostData):
    Used to return a `FezPost`'s data.
  - [ForumCreateData](/ForumCreateData):
    Used to create a new `Forum`.
  - [ForumData](/ForumData):
    Used to return the contents of a `Forum`.
  - [ForumListData](/ForumListData):
    Used to return the ID, title and status of a `Forum`.
  - [ForumSearchData](/ForumSearchData):
    Used to return a (partial) list of forums along with the number of forums in the found set. Similar to CategoryData, but the
    forums need not be from the same category. Instead, this returns forums that match a common attribute acoss all categores.
  - [ImageUploadData](/ImageUploadData):
    Used to upload an image file or refer to an already-uploaded image. Either `filename` or `image` should always be set.
    If both are set, `filename` is ignored and `image` is processed and saved with a new name. A more Swift-y way to do this
    would be an Enum with associated values, except Codable support becomes a pain and makes it difficult to understand
    what the equivalent JSON struct will look like.
  - [MuteKeywordData](/MuteKeywordData):
    Used to obtain the user's current list of keywords for muting public content.
  - [MutedUserData](/MutedUserData):
    Used to obtain the user's list of muted users.
  - [NoteCreateData](/NoteCreateData):
    Used to create a `UserNote` when viewing a user's profile.
  - [NoteData](/NoteData):
    Used to obtain the contents of a `UserNote` for display in a non-profile-viewing context.
  - [PostContentData](/PostContentData):
    Used to create or update a `ForumPost` or `Twarrt`.
  - [PostData](/PostData):
    Used to return a `ForumPost`'s data.
  - [PostSearchData](/PostSearchData):
    Used to return info about a search for `ForumPost`s. Like forums, this returns an array of `PostData.`
    However, this gives the results of a search for posts across all the forums.
  - [PostDetailData](/PostDetailData):
    Used to return a `ForumPost`'s data with full user `LikeType` info.
  - [ProfilePublicData](/ProfilePublicData):
    Used to return a user's public profile contents. For viewing/editing a user's own profile, see `UserProfileData`.
  - [ReportData](/ReportData):
    Used to submit a message with a `Report`.
  - [SeaMonkey](/SeaMonkey):
    Returned by `Barrel`s as a unit representing a user.
  - [TokenStringData](/TokenStringData):
    Used to return a token string for use in HTTP Bearer Authentication.
  - [TwarrtData](/TwarrtData):
    Used to return a `Twarrt`'s data.
  - [TwarrtDetailData](/TwarrtDetailData):
    Used to return a `Twarrt`'s data with full user `LikeType` info.
  - [UserCreateData](/UserCreateData):
    Used to create a new account or sub-account.
  - [UserHeader](/UserHeader):
    Used to obtain a user's current header information (name and image) for attributed content.
  - [UserNotificationData](/UserNotificationData):
    Provides updates about server global state and the logged in user's notifications.
    `userNotificationHandler()` is intended to be called frequently by clients (I mean, don't call it once a second).
  - [UserPasswordData](/UserPasswordData):
    Used to change a user's password. Even when already logged in, users need to provide their current password to set a new password.
  - [UserProfileUploadData](/UserProfileUploadData):
    Used to edit the current user's profile contents. For profile data on users, see `ProfilePublicData`.
  - [UserRecoveryData](/UserRecoveryData):
    Used to attempt to recover an account in a forgotten-password type scenario.
  - [UserSearch](/UserSearch):
    Used to broad search for a user based on any of their name fields.
  - [UserUsernameData](/UserUsernameData):
    Used to change a user's username.
  - [UserVerifyData](/UserVerifyData):
    Used to verify (register) a created but `.unverified` primary account.
  - [FezEditLogData](/FezEditLogData):
    Used to return `FriendlyFezEdit` data for moderators. The only primary data an edit stores is the title, info, and location text fields.
  - [FezModerationData](/FezModerationData):
    Used to return data a moderator needs to moderate a fez.
  - [ForumEditLogData](/ForumEditLogData):
    Used to return `ForumEdit` data for moderators. The only primary data a ForumEdit stores is the title the forum had before the edit.
  - [ForumModerationData](/ForumModerationData):
    Used to return data a moderator needs to moderate a forum.
  - [ForumPostModerationData](/ForumPostModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [ModeratorActionLogData](/ModeratorActionLogData):
    Returns data about an instance of a moderator using their mod powers to edit/delete a user's content, edit a user's profile fields, or change a user's privledges.
  - [PostEditLogData](/PostEditLogData):
    Used to return a `TwarrtEdit` or `ForumPost`'s data for moderators. The two models use the same data structure, as all the fields happen to be the same.
  - [ProfileEditLogData](/ProfileEditLogData):
    Used to return data moderators need to view previous edits a user made to their profile.
    This structure will have either the `profileData` or `profileImage` field populated.
    An array of these stucts is placed inside `ProfileModerationData`.
  - [ProfileModerationData](/ProfileModerationData):
    Used to return data moderators need to evaluate a user's profile. Shows the user's current profile values, past edits, reports made against
    the profile, and the user's profile moderationStatus.
  - [ReportModerationData](/ReportModerationData):
    Used to return data about `Report`s submitted by users. Only Moderators and above have access.
  - [TwarrtModerationData](/TwarrtModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [UserModerationData](/UserModerationData):
    Used to return data a moderator needs to moderate a user.
  - [TestController](/TestController):
    The collection of `/api/v3/test/*` route endpoints and handler functions for unit
    testing and benchmarking purposes.
  - [TwitarrController](/TwitarrController):
    The collection of `/api/v3/twitarr/*` route endpoint and handler functions related
    to the twit-arr stream.
  - [UserController](/UserController):
    The collection of `/api/v3/user/*` route endpoints and handler functions related
    to a user's own data.
  - [UsersController](/UsersController):
    The collection of `/api/v3/user/*` route endpoints and handler functions related
    to a user's own data.

# Global Functions

  - [usernameValidations(username:)](/usernameValidations\(username_\)):
    Three differernt POST structs contain username fields; this fn exists to ensure they all validate the username the same way. This fn is designed to return a list
    of validation failure strings--if it returns an empty array the username is valid.
