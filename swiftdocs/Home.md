# Types

  - [EventParser](/swiftdocs/EventParser):
    Parser for a sched.com `.ics` file, based on https://jococruise2019.sched.com export.
  - [Settings](/swiftdocs/Settings):
    A (hopefully) thread-safe singleton that provides modifiable global settings.
  - [Settings.SettingsValue](/swiftdocs/Settings_SettingsValue):
    Wraps settings properties, making them thread-safe.
  - [SwiftarrErrorMiddleware](/swiftdocs/SwiftarrErrorMiddleware):
    Captures all errors and transforms them into an internal server error HTTP response.
  - [ValidatingDecoder](/swiftdocs/ValidatingDecoder)
  - [DecoderProxy](/swiftdocs/DecoderProxy)
  - [ValidatingJSONDecoder](/swiftdocs/ValidatingJSONDecoder)
  - [Announcement](/swiftdocs/Announcement):
    Admins can create Announcements, which are text strings intended to be shown to all users. All announcements have a 'display until' time,
    and are considered 'active' until their display until time expires.
  - [Barrel](/swiftdocs/Barrel):
    A `Barrel` is typed, named, wrapper for lists. It can also serve as more general purpose
    storage container for any information that can be expressed with strings.
  - [Category](/swiftdocs/Category):
    Categories are used to organize Twit-arr `Forum`s into a managable structure. All `Forum`s
    belong to a single `Category`. A category is classified as one of two types: "admin"
    (an administratively controlled set of forums) or "user" (users can create forums).
  - [DailyTheme](/swiftdocs/DailyTheme):
    Every day during the cruise, there's a theme. This model lets us store the themes for each day, with a bit of text explaining the theme
    and an image related to the theme somehow.
  - [Event](/swiftdocs/Event):
    An `Event` on the official schedule, imported from sched.com's `.ics` format.
  - [FezPost](/swiftdocs/FezPost):
    An individual post within a `FriendlyFez` discussion. A FezPost must contain
    either text content or image content, or both.
  - [Forum](/swiftdocs/Forum):
    A collection of `ForumPost`s on a single topic. Only the `.creatorID` user
    or one with .accessLevel of `.moderator` or above can edit a forum's title
    or place it into a locked state.
  - [ForumEdit](/swiftdocs/ForumEdit):
    When a `Forum` is edited, a `ForumEdit` is created to save the previous title text.
  - [ForumPost](/swiftdocs/ForumPost):
    An individual post within a `Forum`. A ForumPost must contain either text
    content or image content, or both.
  - [ForumPostEdit](/swiftdocs/ForumPostEdit):
    When a `ForumPost` is edited, a `ForumPostEdit` is created and associated with the profile.
  - [FriendlyFez](/swiftdocs/FriendlyFez)
  - [FriendlyFezEdit](/swiftdocs/FriendlyFezEdit):
    When the TEXT FIELDS of a `FriendlyFez` are edited, a `FriendlyFezEdit` is created to save the previous values of its text fields.
    Edits that only modify other fields of a fez--start/end time, type of fez, min/max number of participants--do not cause a FriendlyFezEdit to be created.
  - [ModeratorAction](/swiftdocs/ModeratorAction):
    Each time a moderator performs a moderation action--editing, locking, or deleting a post, forum, or fez, changing a user's access level, issuing a temp quarantine,
    or other moderation-only activities, we log the action by creating one of these records in the database..
  - [ProfileEdit](/swiftdocs/ProfileEdit):
    When a `UserProfile` is edited, a `ProfileEdit` is created and associated with the
    profile. The `ProfileEdit` records the state of the profile just before the edit occurred.
  - [RegistrationCode](/swiftdocs/RegistrationCode):
    A `RegistrationCode` associates a specific pre-generated code with a specific `User`
    account, as well as tracks when the association occurred.
  - [Report](/swiftdocs/Report):
    Twit-arr moderation relies in part on user-submitted reports of content and/or behavior
    which does not conform to community standards. A `Report` can be submitted for Moderator
    review on any of: an individual `Twarrt` or `ForumPost`, an entire `Forum`, a `FezPost`,
    or a `User` (such as for general behavioral pattern, or their profile contents).
  - [Token](/swiftdocs/Token):
    A `Token` model associates a randomly generated string with a `User`.
  - [Twarrt](/swiftdocs/Twarrt):
    An individual post within the Twit-arr stream. A Twarrt must contain either text
    content or image content, or both.
  - [TwarrtEdit](/swiftdocs/TwarrtEdit):
    When a `Twarrt` is edited, a `TwarrtEdit` is created and associated with the
    twarrt.
  - [User](/swiftdocs/User):
    All accounts are of class `User`.
  - [UserNote](/swiftdocs/UserNote):
    A `UserNote` is intended as a free-form test field that will appear on a `UserProfile`,
    in which the viewing `User` can make notes about the profile's user.
  - [FezParticipant](/swiftdocs/FezParticipant):
    A `Pivot` holding a siblings relation between `User` and `FriendlyFez`.
  - [ForumReaders](/swiftdocs/ForumReaders):
    A `Pivot` holding a siblings relation between a `User` and a `Forum`. The pivot tracks how many posts the user has read in the forum.
  - [PostLikes](/swiftdocs/PostLikes):
    A `Pivot` holding a siblings relation between `User` and `ForumPost`.
  - [TwarrtLikes](/swiftdocs/TwarrtLikes):
    A `Pivot` holding a sibllings relation between `User` and `Twarrt`.
  - [SiteErrorMiddleware](/swiftdocs/SiteErrorMiddleware):
    Captures all errors and transforms them into an internal server error HTTP response.
  - [BarrelType](/swiftdocs/BarrelType):
    The type of `Barrel`.
  - [EventType](/swiftdocs/EventType):
    The type of `Event`.
  - [FezType](/swiftdocs/FezType):
    The type of `FriendlyFez`.
  - [LikeType](/swiftdocs/LikeType):
    The type of "like" reaction that a user can apply to a `ForumPost` or `Twarrt`.
    Only positive reactions are provided in `swiftarr`.
  - [ReportType](/swiftdocs/ReportType):
    The type of entity being reported in a `Report`.
  - [ContentModerationStatus](/swiftdocs/ContentModerationStatus):
    Moderation status of a piece of reportable content.
    This enum is used both in Models and in data transfer objects in the API. Be very careful about renaming enum cases or customizing case strings.
  - [UserAccessLevel](/swiftdocs/UserAccessLevel):
    All API endpoints are protected by a minimum user access level.
    This `enum` structure is ordered and should *never* be modified when
    working with stored production `User` data – bad things will happen.
  - [ModeratorActionType](/swiftdocs/ModeratorActionType)
  - [ImageHandlerType](/swiftdocs/ImageHandlerType):
    The type of model for which an `ImageHandler` is processing. This defines the
    size of the thumbnail produced.
  - [ImageSize](/swiftdocs/ImageSize)
  - [TrunkContext.Tab](/swiftdocs/TrunkContext_Tab)
  - [MessagePostContext.InitType](/swiftdocs/MessagePostContext_InitType)
  - [SiteFriendlyFezController.FezTab](/swiftdocs/SiteFriendlyFezController_FezTab)
  - [AdminController](/swiftdocs/AdminController):
    The collection of `/api/v3/admin` route endpoints and handler functions related to admin tasks.
  - [AlertController](/swiftdocs/AlertController):
    The collection of alert endpoints, with routes for:
    \- getting server time,,
    \- getting public address-style announcements,,
    \- getting notifications on alertwords,
    \- getting notificaitons on incoming Fez messages.
  - [AnnouncementCreateData](/swiftdocs/AnnouncementCreateData)
  - [AnnouncementData](/swiftdocs/AnnouncementData)
  - [GlobalNotificationData](/swiftdocs/GlobalNotificationData)
  - [UserNotificationData](/swiftdocs/UserNotificationData)
  - [UserNotificationCountData](/swiftdocs/UserNotificationCountData)
  - [AuthController](/swiftdocs/AuthController):
    The collection of `/api/v3/auth/*` route endpoints and handler functions related
    to authentication.
  - [ClientController](/swiftdocs/ClientController):
    The collection of `/api/v3/client/*` route endpoints and handler functions that provide
    bulk retrieval services for registered API clients.
  - [EventController](/swiftdocs/EventController):
    The collection of `/api/v3/events/*` route endpoints and handler functions related
    to the event schedule.
  - [FezController](/swiftdocs/FezController):
    The collection of /api/v3/fez/\* route endpoints and handler functions related
    to FriendlyFez/LFG barrels.
  - [ForumController](/swiftdocs/ForumController):
    The collection of `/api/v3/forum/*` route endpoints and handler functions related
    to forums.
  - [ImageController](/swiftdocs/ImageController)
  - [ModerationController](/swiftdocs/ModerationController):
    The collection of `/api/v3/mod/*` route endpoints and handler functions related to moderation tasks..
  - [DailyThemeUploadData](/swiftdocs/DailyThemeUploadData):
    Structs in this file should only be used by Admin APIs, that is: API calls that require administrator access.
    For admins to upload new daily themes, or edit existing ones.
  - [EventsUpdateData](/swiftdocs/EventsUpdateData):
    Used to update the `Event` database.
  - [AddedUserData](/swiftdocs/AddedUserData):
    Used to return a newly created sub-account's ID and username.
  - [AlertKeywordData](/swiftdocs/AlertKeywordData):
    Used to obtain the user's current list of alert keywords.
  - [BarrelCreateData](/swiftdocs/BarrelCreateData):
    Used to create a new user-owned `.seamonkey` or `.userWords` `Barrel`.
  - [BarrelData](/swiftdocs/BarrelData):
    Used to return the contents of a user-owned `.seamonkey` or `.userWords` `Barrel`.
  - [BarrelListData](/swiftdocs/BarrelListData):
    Used to obtain a list of user-owned `Barrel` names and IDs.
  - [BlockedUserData](/swiftdocs/BlockedUserData):
    Used to obtain the user's list of blocked users.
  - [CategoryData](/swiftdocs/CategoryData):
    Used to return the ID and title of a `Category`.
  - [CreatedUserData](/swiftdocs/CreatedUserData):
    Used to return a newly created account's ID, username and recovery key.
  - [CurrentUserData](/swiftdocs/CurrentUserData):
    Used to obtain the current user's ID, username and logged-in status.
  - [DailyThemeData](/swiftdocs/DailyThemeData):
    Used to return the day's theme.
  - [EventData](/swiftdocs/EventData):
    Used to obtain an event's details.
  - [FezContentData](/swiftdocs/FezContentData):
    Used to create or update a `FriendlyFez`.
  - [FezData](/swiftdocs/FezData):
    Used to return a `FriendlyFez`'s data.
  - [FezData.MembersOnlyData](/swiftdocs/FezData_MembersOnlyData):
    FezData.MembersOnlyData returns data only available to participants in a Fez.
  - [FezPostData](/swiftdocs/FezPostData):
    Used to return a `FezPost`'s data.
  - [ForumCreateData](/swiftdocs/ForumCreateData):
    Used to create a new `Forum`.
  - [ForumData](/swiftdocs/ForumData):
    Used to return the contents of a `Forum`.
  - [ForumListData](/swiftdocs/ForumListData):
    Used to return the ID, title and status of a `Forum`.
  - [ImageUploadData](/swiftdocs/ImageUploadData):
    Used to upload an image file or refer to an already-uploaded image. Either `filename` or `image` should always be set.
    If both are set, `filename` is ignored and `image` is processed and saved with a new name. A more Swift-y way to do this
    would be an Enum with associated values, except Codable support becomes a pain and makes it difficult to understand
    what the equivalent JSON struct will look like.
  - [MuteKeywordData](/swiftdocs/MuteKeywordData):
    Used to obtain the user's current list of keywords for muting public content.
  - [MutedUserData](/swiftdocs/MutedUserData):
    Used to obtain the user's list of muted users.
  - [NoteCreateData](/swiftdocs/NoteCreateData):
    Used to create a `UserNote` when viewing a user's profile.
  - [NoteData](/swiftdocs/NoteData):
    Used to obtain the contents of a `UserNote` for display in a non-profile-viewing context.
  - [PostContentData](/swiftdocs/PostContentData):
    Used to create or update a `ForumPost` or `Twarrt`.
  - [PostData](/swiftdocs/PostData):
    Used to return a `ForumPost`'s data.
  - [PostSearchData](/swiftdocs/PostSearchData):
    Used to return info about a search for `ForumPost`s. Like forums, this returns an array of `PostData.`
    However, this gives the results of a search for posts across all the forums.
  - [PostDetailData](/swiftdocs/PostDetailData):
    Used to return a `ForumPost`'s data with full user `LikeType` info.
  - [ProfilePublicData](/swiftdocs/ProfilePublicData):
    Used to return a user's public profile contents. For viewing/editing a user's own profile, see `UserProfileData`.
  - [ReportData](/swiftdocs/ReportData):
    Used to submit a message with a `Report`.
  - [SeaMonkey](/swiftdocs/SeaMonkey):
    Returned by `Barrel`s as a unit representing a user.
  - [TokenStringData](/swiftdocs/TokenStringData):
    Used to return a token string for use in HTTP Bearer Authentication.
  - [TwarrtData](/swiftdocs/TwarrtData):
    Used to return a `Twarrt`'s data.
  - [TwarrtDetailData](/swiftdocs/TwarrtDetailData):
    Used to return a `Twarrt`'s data with full user `LikeType` info.
  - [UploadedImageData](/swiftdocs/UploadedImageData):
    Used to return a filename for an uploaded image.
  - [UserCreateData](/swiftdocs/UserCreateData):
    Used to create a new account or sub-account.
  - [UserHeader](/swiftdocs/UserHeader):
    Used to obtain a user's current header information (name and image) for attributed content.
  - [UserPasswordData](/swiftdocs/UserPasswordData):
    Used to change a user's password. Even when already logged in, users need to provide their current password to set a new password.
  - [UserProfileData](/swiftdocs/UserProfileData):
    Used to edit the current user's profile contents. For profile data on other users, see `ProfilePublicData`.
  - [UserRecoveryData](/swiftdocs/UserRecoveryData):
    Used to attempt to recover an account in a forgotten-password type scenario.
  - [UserSearch](/swiftdocs/UserSearch):
    Used to broad search for a user based on any of their name fields.
  - [UserUsernameData](/swiftdocs/UserUsernameData):
    Used to change a user's username.
  - [UserVerifyData](/swiftdocs/UserVerifyData):
    Used to verify (register) a created but `.unverified` primary account.
  - [FezEditLogData](/swiftdocs/FezEditLogData):
    Used to return `FriendlyFezEdit` data for moderators. The only primary data an edit stores is the title, info, and location text fields.
  - [FezModerationData](/swiftdocs/FezModerationData):
    Used to return data a moderator needs to moderate a fez.
  - [ForumAdminData](/swiftdocs/ForumAdminData)
  - [ForumEditLogData](/swiftdocs/ForumEditLogData):
    Used to return `ForumEdit` data for moderators. The only primary data a ForumEdit stores is the title the forum had before the edit.
  - [ForumModerationData](/swiftdocs/ForumModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [ForumPostModerationData](/swiftdocs/ForumPostModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [ModeratorActionLogData](/swiftdocs/ModeratorActionLogData):
    Returns data about an instance of a moderator using their mod powers to edit/delete a user's content, edit a user's profile fields, or change a user's privledges.
  - [PostEditLogData](/swiftdocs/PostEditLogData):
    Used to return a `TwarrtEdit` or `ForumPost`'s data for moderators. The two models use the same data structure, as all the fields happen to be the same.
  - [ReportAdminData](/swiftdocs/ReportAdminData):
    Used to return data about `Report`s submitted by users. Only Moderators and above have access.
  - [TwarrtModerationData](/swiftdocs/TwarrtModerationData):
    Used to return data a moderator needs to moderate a twarrt.
  - [TestController](/swiftdocs/TestController):
    The collection of `/api/v3/test/*` route endpoints and handler functions for unit
    testing and benchmarking purposes.
  - [TwitarrController](/swiftdocs/TwitarrController):
    The collection of `/api/v3/twitarr/*` route endpoint and handler functions related
    to the twit-arr stream.
  - [UserController](/swiftdocs/UserController):
    The collection of `/api/v3/user/*` route endpoints and handler functions related
    to a user's own data.
  - [UsersController](/swiftdocs/UsersController):
    The collection of `/api/v3/user/*` route endpoints and handler functions related
    to a user's own data.
  - [ErrorResponse](/swiftdocs/ErrorResponse):
    All errors returned in HTTP responses use this structure.
    `error` is always true, `reason` concatenates all errors into a single string, and `fieldErrors` breaks errors up by field name
    of the request's body content, if available. Only content validation errors actaully use `fieldErrors`.
    Field-specific validation errors are keyed by the path to the field that caused the error. Validation errors that aren't specific to an input field
    (e.g. an error indicating that one of two fields may be empty, but not both) are all concatenated and placed into a `general` key in `fieldErrors`.
    This means lthat all errors are both in `error` (concatenated into a single string), and also in `fieldErrors` (split into fields).
  - [UserCacheData](/swiftdocs/UserCacheData)
  - [Application.UserCacheStorage](/swiftdocs/Application_UserCacheStorage):
    This is the datatype that gets stored in UserCacheStorage. Vapor's Services API uses this.
  - [Application.UserCacheStorageKey](/swiftdocs/Application_UserCacheStorageKey):
    Storage key used by Vapor's Services API. Used by UserCache to access its cache data.
  - [Application.UserCacheLockKey](/swiftdocs/Application_UserCacheLockKey):
    A simple mutex lock provided by Vapor's Services API.. All code blocks that are protected
    with this lock's `withLock()` method are serialized against each other.
  - [Application.UserCacheStartup](/swiftdocs/Application_UserCacheStartup):
    After boot but before handling requests, this code runs to fill the cache with data on all known
    `User`s. LifecycleHandler is another part of Vapor's Services API.
  - [Request.UserCache](/swiftdocs/Request_UserCache)
  - [RequireVerifiedMiddleware](/swiftdocs/RequireVerifiedMiddleware)
  - [RequireModeratorMiddleware](/swiftdocs/RequireModeratorMiddleware)
  - [RequireTHOMiddleware](/swiftdocs/RequireTHOMiddleware)
  - [RequireAdminMiddleware](/swiftdocs/RequireAdminMiddleware)
  - [ValidationFailure](/swiftdocs/ValidationFailure)
  - [ValidationError](/swiftdocs/ValidationError)
  - [ValidatingKeyedContainer](/swiftdocs/ValidatingKeyedContainer)
  - [CreateAdminUser](/swiftdocs/CreateAdminUser):
    A `Migration` that creates the admin user upon startup. The password and recovery key are
    read from environment variables `ADMIN_PASSWORD` and `RECOVERY_KEY` if present, otherwise
    defaults are used.
  - [CreateCategories](/swiftdocs/CreateCategories):
    A `Migration` that creates an initial set of categories for `Forum`s.
  - [SetInitialCategoryForumCounts](/swiftdocs/SetInitialCategoryForumCounts):
    A `Migration` that initializes the ForumCount field in each category. This migration should run after
    all the migrations that generate forum threads.
  - [CreateClientUsers](/swiftdocs/CreateClientUsers):
    A `Migration` that creates a set of registered client users during startup, from a
    `registered-clients.txt` file located in the `seeds/` subdirectory of the project. The file
    must be of the format:
  - [CreateEventForums](/swiftdocs/CreateEventForums):
    A `Migration` that creates `Forum`s for each `Event` in the schedule.
  - [CreateEvents](/swiftdocs/CreateEvents):
    A `Migration` that imports the event schedule from a `schedule.ics` file
    located in the `seeds/` subdirectory of the project.
  - [CreateForums](/swiftdocs/CreateForums):
    A `Migration` that creates an initial set of Twit-arr official `Forum`s.
  - [CreateRegistrationCodes](/swiftdocs/CreateRegistrationCodes):
    A `Migration` that populates the `RegistrationCode` database from a `registration-codes.txt`
    file located in the `seeds/` subdirectory of the project.
  - [CreateCustomEnums](/swiftdocs/CreateCustomEnums)
  - [CreateAnnouncementSchema](/swiftdocs/CreateAnnouncementSchema)
  - [CreateBarrelSchema](/swiftdocs/CreateBarrelSchema)
  - [CreateCategorySchema](/swiftdocs/CreateCategorySchema)
  - [CreateDailyThemeSchema](/swiftdocs/CreateDailyThemeSchema)
  - [CreateEventSchema](/swiftdocs/CreateEventSchema)
  - [CreateFezPostSchema](/swiftdocs/CreateFezPostSchema)
  - [CreateForumSchema](/swiftdocs/CreateForumSchema)
  - [CreateForumEditSchema](/swiftdocs/CreateForumEditSchema)
  - [CreateForumPostEditSchema](/swiftdocs/CreateForumPostEditSchema)
  - [CreateForumReadersSchema](/swiftdocs/CreateForumReadersSchema)
  - [CreateForumPostSchema](/swiftdocs/CreateForumPostSchema)
  - [CreateFriendlyFezSchema](/swiftdocs/CreateFriendlyFezSchema)
  - [CreateFriendlyFezEditSchema](/swiftdocs/CreateFriendlyFezEditSchema)
  - [CreateFezParticipantSchema](/swiftdocs/CreateFezParticipantSchema)
  - [CreateModeratorActionSchema](/swiftdocs/CreateModeratorActionSchema)
  - [CreatePostLikesSchema](/swiftdocs/CreatePostLikesSchema)
  - [CreateProfileEditSchema](/swiftdocs/CreateProfileEditSchema)
  - [CreateRegistrationCodeSchema](/swiftdocs/CreateRegistrationCodeSchema)
  - [CreateReportSchema](/swiftdocs/CreateReportSchema)
  - [CreateTokenSchema](/swiftdocs/CreateTokenSchema)
  - [CreateTwarrtSchema](/swiftdocs/CreateTwarrtSchema)
  - [CreateTwarrtEditSchema](/swiftdocs/CreateTwarrtEditSchema)
  - [CreateTwarrtLikesSchema](/swiftdocs/CreateTwarrtLikesSchema)
  - [CreateUserSchema](/swiftdocs/CreateUserSchema)
  - [CreateUserNoteSchema](/swiftdocs/CreateUserNoteSchema)
  - [CreateTestData](/swiftdocs/CreateTestData):
    A `Migration` that seeds the db with test data. Once we have clients that can post data, we can get rid of this file.
  - [CreateTestUsers](/swiftdocs/CreateTestUsers):
    A `Migration` that creates a set of test users during startup, so that there exists one
    at each `.accessLevel`. This migration should only be run in non-production environments.
  - [Application.ImageHandlerStorage](/swiftdocs/Application_ImageHandlerStorage):
    This is the datatype that gets stored in UserCacheStorage. Vapor's Services API uses this.
  - [Application.ImageHandlerStorageKey](/swiftdocs/Application_ImageHandlerStorageKey):
    Storage key used by Vapor's Services API. Used by UserCache to access its cache data.
  - [ElementSanitizerTag](/swiftdocs/ElementSanitizerTag):
    This tag should output-sanitize all string values in self, replacing existing values.
    For each string, it should encode the chars &\<\>"'/ into their HTML entities, preventing them from being interpreted as HTML
    commands when Leaf inserts them into HTML Element contexts. For inserting into other contexts, other sanitizing should be done.
    See https://cheatsheetseries.owasp.org/cheatsheets/Cross\_Site\_Scripting\_Prevention\_Cheat\_Sheet.html
  - [AddJocomojiTag](/swiftdocs/AddJocomojiTag):
    Runs the element sanitizer on the given string, and then converts Jocomoji (specific string tags with the form :tag:)
    into inline images. Generally, use this tag for user text that isn't posts.
  - [FormatPostTextTag](/swiftdocs/FormatPostTextTag):
    Runs the element sanitizer on the given string, converts Jocomoji (specific string tags with the form :tag:)
    into inline images, and then converts substrings of the forum "@username"  and "\#hashtag" into links.
  - [RelativeTimeTag](/swiftdocs/RelativeTimeTag):
    Turns a Date string into a relative date string. Argument is a ISO8601 formatted Date, or what JSON encoding
    does to Date values. Output is a string giving a relative time in the past (from now) indicating the approximate time of the Date.
  - [EventTimeTag](/swiftdocs/EventTimeTag):
    Returns a string descibing when an event is taking place. Shows both the start and end time.
    Usage in Leaf templates:: \#eventTime(startTime, endTime) -\> String
  - [AvatarTag](/swiftdocs/AvatarTag):
    Inserts an <img> tag for the given user's avatar image. Presents a default image if the user doesn't have an image.
    Note: If we implement identicons at the API level, users will always have images, and the 'generic user' image here is just a fallback.
  - [NotificationsMiddleware](/swiftdocs/NotificationsMiddleware):
    NotificationsMiddleware gets attached to Site routes, and periodically calls an API notification endpoint to get user notifications.
    The user notificaiton counts are then attached ot the user's Session.
  - [SiteAdminController](/swiftdocs/SiteAdminController)
  - [SiteAdminController.AnnouncementViewData](/swiftdocs/SiteAdminController_AnnouncementViewData)
  - [TrunkContext](/swiftdocs/TrunkContext)
  - [PaginatorContext](/swiftdocs/PaginatorContext):
    Context required for a paginator control. A page may include "paginator.leaf" multiple times to place multiples of the same paginator, but
    the context is set up to only allow one paginator per page, at a path of "/paginator" from the context root. I could enforce this with a protocol, but ... meh.
  - [PaginatorContext.PageInfo](/swiftdocs/PaginatorContext_PageInfo)
  - [MessagePostContext](/swiftdocs/MessagePostContext)
  - [MessagePostFormContent](/swiftdocs/MessagePostFormContent)
  - [TwarrtQuery](/swiftdocs/TwarrtQuery)
  - [ReportPageContext](/swiftdocs/ReportPageContext)
  - [SiteController](/swiftdocs/SiteController)
  - [SiteEventsController](/swiftdocs/SiteEventsController)
  - [SiteForumController](/swiftdocs/SiteForumController)
  - [LeafFezPostData](/swiftdocs/LeafFezPostData)
  - [CreateFezPostFormContent](/swiftdocs/CreateFezPostFormContent)
  - [FezCreateUpdatePageContext](/swiftdocs/FezCreateUpdatePageContext)
  - [SiteFriendlyFezController](/swiftdocs/SiteFriendlyFezController)
  - [SiteLoginController](/swiftdocs/SiteLoginController)
  - [SiteLoginController.LoginPageContext](/swiftdocs/SiteLoginController_LoginPageContext)
  - [SiteLoginController.UserCreatedContext](/swiftdocs/SiteLoginController_UserCreatedContext)
  - [SiteModController](/swiftdocs/SiteModController):
    SiteModController handles a bunch of pages that exist to moderate user content. There's a `.moderator` value in `UserAccessLevel`,
    but that doesn't mean that everything in this controller is accessible by moderators.
  - [SiteModController.ReportContentGroup](/swiftdocs/SiteModController_ReportContentGroup)
  - [SiteSeamailController](/swiftdocs/SiteSeamailController)
  - [SiteTwitarrController](/swiftdocs/SiteTwitarrController)
  - [SiteTwitarrController.TweetEditPageContext](/swiftdocs/SiteTwitarrController_TweetEditPageContext)
  - [SiteUserController](/swiftdocs/SiteUserController)

# Protocols

  - [RCFValidatable](/swiftdocs/RCFValidatable)
  - [APIRouteCollection](/swiftdocs/APIRouteCollection)
  - [ContentFilterable](/swiftdocs/ContentFilterable):
    A `Protocol` used to provide convenience functions for Models that return content that is filterable.
    Adopting the protocol requires implmenting `contentTextStrings()` which returns an array of 'content'
    strings that should be scanned in a filter operation.
  - [Reportable](/swiftdocs/Reportable)
  - [UserBookmarkable](/swiftdocs/UserBookmarkable):
    A `Protocol` for model objects that can be bookmarked.
    Return content that can be bookmarked by the user on a per-model basis.
  - [SiteControllerUtils](/swiftdocs/SiteControllerUtils)

# Global Functions

  - [configure(\_:​)](/swiftdocs/configure\(__\)):
    Called before your application initializes. Calls several other config methos do its work. Sub functions are only
    here for easier organization. If order-of-initialization issues arise, rearrange as necessary.
  - [configureSettings(\_:​)](/swiftdocs/configureSettings\(__\))
  - [HTTPServerConfiguration(\_:​)](/swiftdocs/HTTPServerConfiguration\(__\))
  - [databaseConnectionConfiguration(\_:​)](/swiftdocs/databaseConnectionConfiguration\(__\))
  - [configureMiddleware(\_:​)](/swiftdocs/configureMiddleware\(__\))
  - [configureSessions(\_:​)](/swiftdocs/configureSessions\(__\))
  - [configureLeaf(\_:​)](/swiftdocs/configureLeaf\(__\))
  - [configureMigrations(\_:​)](/swiftdocs/configureMigrations\(__\))
  - [routes(\_:​)](/swiftdocs/routes\(__\)):
    Register your application's routes here.

# Global Variables

  - [usernameSeparatorString](/swiftdocs/usernameSeparatorString)

# Extensions

  - [Application](/swiftdocs/Application)
  - [CharacterSet](/swiftdocs/CharacterSet)
  - [Comparable](/swiftdocs/Comparable)
  - [Date](/swiftdocs/Date)
  - [EventLoopFuture](/swiftdocs/EventLoopFuture)
  - [ExportableFormat](/swiftdocs/ExportableFormat)
  - [Formatter](/swiftdocs/Formatter)
  - [ISO8601DateFormatter](/swiftdocs/ISO8601DateFormatter)
  - [JSONDecoder.DateDecodingStrategy](/swiftdocs/JSONDecoder_DateDecodingStrategy)
  - [JSONEncoder.DateEncodingStrategy](/swiftdocs/JSONEncoder_DateEncodingStrategy)
  - [Model](/swiftdocs/Model)
  - [PathComponent](/swiftdocs/PathComponent)
  - [Request](/swiftdocs/Request)
  - [SiblingsProperty](/swiftdocs/SiblingsProperty)
  - [String](/swiftdocs/String)
  - [UUID](/swiftdocs/UUID)
