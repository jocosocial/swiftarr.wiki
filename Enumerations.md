Most of these are used in Model object fields, and are also used in API-level data transfer objects. Future work should probably decouple these.

The reason is: It's difficult enough to reason about how to modify an Enum that's directly tied to database values. When that same enum is *also* directly tied to API structures it becomes incredibly difficult to modify successfully.

Enum | Notes
--- | ---
[[BarrelType]] | Identifies the purpose of a Barrel. Most barrel types have specific wrapping APIs, but some APIs refer to Barrels directly.
[[EventType]] | Types of Schedule Events.
[[FezType]] | Types of Fezzes. Importantly, a '.closed' Fez is also known as a Seamail.
[[LikeType]] | Laugh, Like, Love. The allowed reaction types.
[[ModeratorActionType]] | Used in the Moderation Action Log. Describes what type of mod action the mod performed.
[[ReportType]] | The type of entity being reported in a User Report.
[[SwiftarrClientApp]] | Names of client apps that consume the Swiftarr API. Used by [[SettingsAppFeaturePair]].
[[SwiftarrFeature]] | Functional areas of the Swiftarr API. Used by [[SettingsAppFeaturePair]].
[[UserAccessLevel]] | Determines what operations a user is allowed to perform. 