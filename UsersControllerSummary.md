Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/users/find/:userSearchString](UsersController#findhandler_) | Retrieves a user's [[UserHeader]] using either an userID or a username.
| GET    | [/api/v3/users/match/allnames/:search_string](UsersController#matchallnameshandler_) | Retrieves the first 10 users containing the specified substring in .username, .displayName, or .realName
| GET    | [/api/v3/users/match/username/:search_string](UsersController#matchusernamehandler_) | Retrieves all usernames containing the specified substring.
| GET    | [/api/v3/users/:user_id](UsersController#headerhandler_) | Retrieves the specified user's [[UserHeader]] info.
| GET    | [/api/v3/users/:user_id/profile](UsersController#profilehandler_) | Retrieves the specified user's profile.
| POST   | [/api/v3/users/:user_id/block](UsersController#blockhandler_) | Blocks the specified User.
| POST   | [/api/v3/users/:user_id/mute](UsersController#mutehandler_) | Mutes the specified User for the current user.
| POST   | [/api/v3/users/:user_id/note](UsersController#notecreatehandler_) | Saves a UserNote associated with the specified user and the current user.
| POST   | [/api/v3/users/:user_id/note/delete](UsersController#notedeletehandler_) | Deletes an existing UserNote.
| DELETE | [/api/v3/users/:user_id/note](UsersController#notedeletehandler_) | Deletes an existing UserNote.
| GET    | [/api/v3/users/:user_id/note](UsersController#notehandler_) | Retrieves an existing UserNote associated with the specified user's profile and the current user.
| POST   | [/api/v3/users/:user_id/report](UsersController#reporthandler_) | Creates a Report regarding the specified user's profile, either the text fields or the avatar image.
| POST   | [/api/v3/users/:user_id/unblock](UsersController#unblockhandler_) | Removes a block of the specified User.
| POST   | [/api/v3/users/:user_id/unmute](UsersController#unmutehandler_) | Removes a mute of the specified User by the current user.
