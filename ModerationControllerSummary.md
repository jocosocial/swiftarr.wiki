All methods in this controller require Moderator access level.

Method | Path | Comment
--- | --- | ---
| GET    | /api/v3/mod/reports                                         | Retrieves the full `Report` model of all user reports.
| POST   | /api/v3/mod/reports/:report_id/handleall                    | This call is how a Moderator can take a user Report off the queue and begin handling it. 
| POST   | /api/v3/mod/reports/:report_id/closeall                     | Closes all reports filed against the same piece of content as the given report.
| GET    | /api/v3/mod/moderationlog                                   | Retrieves ModeratorAction records.
| GET    | /api/v3/mod/twarrt/:twarrt_id                               | Returns info moderators need to review a twarrt.
| POST   | /api/v3/mod/twarrt/:twarrt_id/setstate/:mod_state           | Sets the moderation state on twarrt_id to the [[ContentModerationStatus]] in mod_state
| GET    | /api/v3/mod/forumpost/:post_id                              | Returns info moderators need to review a forumPost
| POST   | /api/v3/mod/forumpost/:post_id/setstate/:mod_state          | Sets the moderation state on post_id to the [[ContentModerationStatus]] in mod_state
| GET    | /api/v3/mod/forum/:forum_id                                 | Returns info moderators need to review a forum
| POST   | /api/v3/mod/forum/:forum_id/setstate/:mod_state             | Sets the moderation state on forum_id to the [[ContentModerationStatus]] in mod_state
| GET    | /api/v3/mod/fez/:fez_id                                     | Returns info moderators need to review a fez
| POST   | /api/v3/mod/fez/:fez_id/setstate/:mod_state                 | Sets the moderation state on fez_id to the [[ContentModerationStatus]] in mod_state
| GET    | /api/v3/mod/profile/:user_id                                | Returns info moderators need to review a user's profile
| POST   | /api/v3/mod/profile/:user_id/setstate/:mod_state            | Sets the moderation state on the users *profile* to the [[ContentModerationStatus]] in mod_state
| GET    | /api/v3/mod/user/:user_id                                   | Returns info moderators need to review a User
| POST   | /api/v3/mod/user/:user_id/setaccesslevel/:access_level      | Sets a user's [[UserAccessLevel]]
| POST   | /api/v3/mod/user/:user_id/tempquarantine/:quarantine_length | Prevents a user from creating/modifying content for quarantine_length hours
