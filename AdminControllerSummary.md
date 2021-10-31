Method | Path | Comment
--- | --- | ---
| POST   | [/api/v3/admin/dailytheme/create](AdminController#adddailythemehandler_) | Creates a new daily theme for a day of the cruise (or some other day). 
| POST   | [/api/v3/admin/dailytheme/:daily_theme_id/edit](AdminController#editdailythemehandler_) |Edits an existing daily theme.
| POST   | [/api/v3/admin/dailytheme/:daily_theme_id/delete](AdminController#deletedailythemehandler_) |Deletes a daily theme.
| DELETE | [/api/v3/admin/dailytheme/:daily_theme_id](AdminController#deletedailythemehandler_) |Deletes a daily theme.
| GET    | [/api/v3/admin/serversettings](AdminController#settingshandler_) |Returns the current state of the server's Settings structure.
| POST   | [/api/v3/admin/serversettings/update](AdminController#settingsupdatehandler_) |Updates a bunch of settings in the Settings.shared object.
| POST   | [/api/v3/admin/schedule/update](AdminController#scheduleuploadposthandler_) |Handles the POST of a new schedule .ics file.
| GET    | [/api/v3/admin/schedule/verify](AdminController#schedulechangeverificationhandler_)  |Returns a struct showing the differences between the current schedule and the (already uploaded and saved to a local file) new schedule
| POST   | [/api/v3/admin/schedule/update/apply](AdminController#schedulechangeapplyhandler_) |Applies schedule changes to the schedule. 
| GET    | [/api/v3/admin/regcodes/stats](AdminController#regcodestatshandler_) | Returns basic stats about reg code usage.
| GET    | [/api/v3/admin/regcodes/find/:search_string](AdminController#userforregcodehandler_) | Checks whether a user has been associated with a registration code.
