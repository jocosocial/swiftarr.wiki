## Account Management

Method | Path | Comment
--- | --- | ---
| POST   | [/api/v3/user/create](UserController#createhandler_) | Creates a new User account. Open access.
| POST   | [/api/v3/user/add](UserController#addhandler_) | Adds a new User sub-account to the current user. Must be logged in.
| POST   | [/api/v3/user/verify](UserController#verifyhandler_) | Changes a User.accessLevel from .unverified to .verified
| POST   | [/api/v3/user/password](UserController#passwordhandler_) | Updates a user's password to the supplied value, encrypted.
| POST   | [/api/v3/user/username](UserController#usernamehandler_) | Changes a user's own username
| POST   | [/api/v3/user/:target_user/username](UserController#usernamehandler_) | Changes the target user's username. Mod only.
| GET    | [/api/v3/user/whoami](UserController#whoamihandler_) | Returns the current user's .id, .username and whether they're currently logged in.

## Profile and Avatar

Method | Path | Comment
--- | --- | ---
| POST   | [/api/v3/user/image](UserController#imagehandler_) | Sets the user's profile image.
| POST   | [/api/v3/user/image/remove](UserController#imageremovehandler_) | Removes the user's profile image.
| DELETE | [/api/v3/user/image](UserController#imageremovehandler_) | Removes the user's profile image.
| DELETE | [/api/v3/user/:target_user/image](UserController#imageremovehandler_) | Removes the target user's profile image. Mods only.
| GET    | [/api/v3/user/profile](UserController#profilehandler_) | Retrieves the user's own profile data.
| POST   | [/api/v3/user/profile](UserController#profileupdatehandler_) | Updates the user's profile.
| POST   | [/api/v3/user/:target_user/profile](UserController#profileupdatehandler_) | Updates given the user's profile. Mods only.

## Blocked Users, Muted Users, Muted Words, Notes

These are all lists of things that the user can manage and the lists are all tied to the user's account. Methods to add/remove blocks, mutes, and notes are in the [[UsersController]] for reasons that aren't quite clear.

Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/user/blocks](UserController#blockshandler_) | Returns a list of the user's currently blocked users.
| GET    | [/api/v3/user/mutes](UserController#muteshandler_) | Returns a list of the user's currently muted users.
| GET    | [/api/v3/user/notes](UserController#noteshandler_) | Retrieves all notes the current user has written about other users.
| GET    | [/api/v3/user/mutewords](UserController#mutewordshandler_) | Returns a list of the user's currently muted keywords.
| POST   | [/api/v3/user/mutewords/add/:mute_word](UserController#mutewordsaddhandler_) | Adds a string to the user's "Muted Keywords" barrel.
| POST   | [/api/v3/user/mutewords/remove/:mute_word](UserController#mutewordsremovehandler_) | Removes a string from the user's "Muted Keywords" barrel.

## Barrels

Barrels are a mechanism for storing lists of either IDs or strings in Swiftarr. Swiftarr uses barrels internally for Blocks, Mutes, Mutewords, Bookmarks, and Favorite Events, but those all have specific APIs to access them as well as server support for acting on their contents. As it turns out, there may not be a very strong use case for barrels as a generic data store.

Method | Path | Comment
--- | --- | ---
| POST   | [/api/v3/user/barrel](UserController#createbarrelhandler_) | Creates a new user-owned Barrel.
| GET    | [/api/v3/user/barrels](UserController#barrelshandler_) | Returns a list of all the user's barrels.
| GET    | [/api/v3/user/barrels/seamonkey](UserController#seamonkeybarrelshandler_) | Returns a list of all the user's .seamonkey type barrels.
| GET    | [/api/v3/user/barrels/:barrel_id](UserController#barrelhandler_) | Returns the specified Barrel's data as BarrelData.
| POST   | [/api/v3/user/barrels/:barrel_id/add/:string](UserController#barreladdhandler_) | Adds an item (either UUID or String) to the specified Barrel.
| POST   | [/api/v3/user/barrels/:barrel_id/delete](UserController#deletebarrelhandler_) | Deletes the specified Barrel.
| POST   | [/api/v3/user/barrels/:barrel_id/remove/:string](UserController#barrelremovehandler_) | Removes an item (either UUID or String) from the specified Barrel.
| POST   | [/api/v3/user/barrels/:barrel_id/rename/:barrel_name](UserController#renamebarrelhandler_) | Renames the specified Barrel.

## Alertwords - NOT FULLY BAKED

Alertword methods let users set up a list of words and receive notifications when any post is created that contains one of those words. Although you can create the alertword lists, code to actually check the contents of each new post does not yet exist, nor does the notification endpoint support delivering such notifications as yet.

Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/user/alertwords](UserController#alertwordshandler_) | Returns a list of the user's current alert keywords in AlertKeywordData barrel format.
| POST   | [/api/v3/user/alertwords/add/:alert_word](UserController#alertwordsaddhandler_) | Adds a string to the user's "Alert Keywords" barrel.
| POST   | [/api/v3/user/alertwords/remove/:alert_word](UserController#alertwordsremovehandler_) | Removes a string from the user's "Alert Keywords" barrel.

