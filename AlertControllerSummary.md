Method | Path | Comment
--- | --- | ---
| GET    | /api/v3/notification/global                                 | Retrieve info on the number of each type of notification supported by Swiftarr.
| GET    | /api/v3/notification/user                                   | Retrieve info on the number of each type of notification supported by Swiftarr.
| GET    | /api/v3/notification/announcements                          | Returns all active announcements.
| GET    | /api/v3/notification/dailythemes                            | Returns information about all the daily themes currently registered.
| GET    | /api/v3/notification/announcement/:announcement_id          | Returns a single announcement, identified by its ID.
| POST   | /api/v3/notification/announcement/create                    | Create a new announcement. Requires THO access.
| POST   | /api/v3/notification/announcement/:announcement_id/edit     | Edits an existing announcement. Requires THO access.
| POST   | /api/v3/notification/announcement/:announcement_id/delete   | Deletes an existing announcement.
| DELETE | /api/v3/notification/announcement/:announcement_id          | Deletes an existing announcement.
