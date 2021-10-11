All methods in this controller require Moderator access level.

Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/mod/reports](ModerationController#reportshandler_) | Retrieves the full `Report` model of all user reports.
| POST   | [/api/v3/mod/reports/:report_id/handleall](ModerationController#beginprocessingreportshandler_) | This call is how a Moderator can take a user Report off the queue and begin handling it. 
| POST   | [/api/v3/mod/reports/:report_id/closeall](ModerationController#closereportshandler_) | Closes all reports filed against the same piece of content as the given report.
| GET    | [/api/v3/mod/moderationlog](ModerationController#moderatoractionloghandler_) | Retrieves ModeratorAction records.
| GET    | [/api/v3/mod/twarrt/:twarrt_id](ModerationController#twarrtmoderationhandler_) | Returns info moderators need to review a twarrt.
| POST   | [/api/v3/mod/twarrt/:twarrt_id/setstate/:mod_state](ModerationController#twarrtsetmoderationstatehandler_) | Sets the moderation state on twarrt_id to the [[ContentModerationStatus]] in mod_state
| GET    | [/api/v3/mod/forumpost/:post_id](ModerationController#forumpostmoderationhandler_) | Returns info moderators need to review a forumPost
| POST   | [/api/v3/mod/forumpost/:post_id/setstate/:mod_state](ModerationController#forumpostsetmoderationstatehandler_) | Sets the moderation state on post_id to the [[ContentModerationStatus]] in mod_state
| GET    | [/api/v3/mod/forum/:forum_id](ModerationController#forummoderationhandler_) | Returns info moderators need to review a forum
| POST   | [/api/v3/mod/forum/:forum_id/setstate/:mod_state](ModerationController#forumsetmoderationstatehandler_) | Sets the moderation state on forum_id to the [[ContentModerationStatus]] in mod_state
| GET    | [/api/v3/mod/fez/:fez_id](ModerationController#fezmoderationhandler_) | Returns info moderators need to review a fez
| POST   | [/api/v3/mod/fez/:fez_id/setstate/:mod_state](ModerationController#fezsetmoderationstatehandler_) | Sets the moderation state on fez_id to the [[ContentModerationStatus]] in mod_state
| GET    | [/api/v3/mod/profile/:user_id](ModerationController#profilemoderationhandler_) | Returns info moderators need to review a user's profile
| POST   | [/api/v3/mod/profile/:user_id/setstate/:mod_state](ModerationController#profilesetmoderationstatehandler_) | Sets the moderation state on the users *profile* to the [[ContentModerationStatus]] in mod_state
| GET    | [/api/v3/mod/user/:user_id](ModerationController#usermoderationhandler_) | Returns info moderators need to review a User
| POST   | [/api/v3/mod/user/:user_id/setaccesslevel/:access_level](ModerationController#usersetaccesslevelhandler_) | Sets a user's [[UserAccessLevel]]
| POST   | [/api/v3/mod/user/:user_id/tempquarantine/:quarantine_length](ModerationController#applyusertempquarantine_) | Prevents a user from creating/modifying content for quarantine_length hours

## Reports and ModeratorActions

Users may report CoC violations against any user-created content. Moderators can then view these reports and take actions to edit/delete the content, and also take action against the user who authored the content. Reports aren't a necessary step; mods can just jump in and moderate content and users. But, Swiftarr can tie reports to ModeratorActions, as in this example:

1. One or more users report on an offensive tweet.
2. A mod sees the reports and begins handling them (clicks a Handle button), which calls /api/v3/mod/reports/:report_id/handleall. Other mods can now see the reports are being handled by that mod, and can focus on something else.
3. The mod edits the offensive tweet.
4. The mod gives the poster of the tweet a 2 hour timeout (temp quarantine, they can't post during this time).
5. The mod closes the reports they were handling (clicks a button which calls /api/v3/mod/reports/:report_id/closeall).

When the mod used their mod powers in steps 3 and 4, Swiftarr created ModeratorAction logging records of what they did. And, because they were actively handling reports when they performed the mod actions, those log records reference the reports.

Mods can review the ModeratorAction logs to see what other mods have done.
