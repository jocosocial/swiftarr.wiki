Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/notification/global](AlertController#globalnotificationhandler_) | Retrieve info on the number of each type of notification supported by Swiftarr.
| GET    | [/api/v3/notification/user](AlertController#globalnotificationhandler_) | Retrieve info on the number of each type of notification supported by Swiftarr.
| WS     | [/api/v3/notification/socket](AlertController#createnotificationsocket__) | Opens a WebSocket to receive notification updates.
| GET    | [/api/v3/notification/announcements](AlertController#getannouncements_) | Returns all active announcements.
| GET    | [/api/v3/notification/dailythemes](AlertController#getdailythemes_) | Returns information about all the daily themes currently registered.
| GET    | [/api/v3/notification/announcement/:announcement_id](AlertController#getsingleannouncement_) | Returns a single announcement, identified by its ID.
| POST   | [/api/v3/notification/announcement/create](AlertController#createannouncement_)| Create a new announcement. Requires THO access.
| POST   | [/api/v3/notification/announcement/:announcement_id/edit](AlertController#editannouncement_) | Edits an existing announcement. Requires THO access.
| POST   | [/api/v3/notification/announcement/:announcement_id/delete](AlertController#deleteannouncement_) | Deletes an existing announcement.
| DELETE | [/api/v3/notification/announcement/:announcement_id](AlertController#deleteannouncement_) | Deletes an existing announcement.
