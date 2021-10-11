Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/image/full/:image_filename](ImageController#getimage_fullhandler_) | Full size image.
| GET    | [/api/v3/image/thumb/:image_filename](ImageController#getimage_thumbnailhandler_) | Thumbnail size image.
| GET    | [/api/v3/image/user/identicon/:user_id](ImageController#getuseridenticonhandler_) | Returns a user's identicon avatar image, even if that user has a custom avatar set.
| GET    | [/api/v3/image/user/full/:user_id](ImageController#getuseravatarhandler_) | Gets the full-size avatar image for the given user.
| GET    | [/api/v3/image/user/thumb/:user_id](ImageController#getuseravatarhandler_) | Gets the thumbnail avatar image for the given user.
| GET    | [/api/v3/image/archive/:image_filename](ImageController#getimage_archivedlhandler_) | Archived image; mods only.
