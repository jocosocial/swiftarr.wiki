Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/twitarr/](TwitarrController#twarrtshandler_) | Retrieve an array of Twarrts. This query supports several optional query parameters.
| GET    | [/api/v3/twitarr/:twarrt_id](TwitarrController#twarrthandler_) | Retrieve the specified Twarrt with full user LikeType data.
| POST   | [/api/v3/twitarr/create](TwitarrController#twarrtcreatehandler_) | Create a new Twarrt in the twitarr stream.
| POST   | [/api/v3/twitarr/:twarrt_id/reply](TwitarrController#replyhandler_) | Create a Twarrt as a reply to an existing twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/delete](TwitarrController#twarrtdeletehandler_) | Delete the specified Twarrt.
| DELETE | [/api/v3/twitarr/:twarrt_id](TwitarrController#twarrtdeletehandler_) | Delete the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/update](TwitarrController#twarrtupdatehandler_) | Update the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/report](TwitarrController#twarrtreporthandler_) | Create a Report regarding the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/bookmark](TwitarrController#bookmarkaddhandler_) | Add a bookmark of the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/bookmark/remove](TwitarrController#bookmarkremovehandler_) | Remove a bookmark of the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/reply](TwitarrController#replyhandler_) | Create a Twarrt as a reply to an existing twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/laugh](TwitarrController#twarrtlaughhandler_) | Add a "laugh" reaction to the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/like](TwitarrController#twarrtlikehandler_) | Add a "like" reaction to the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/love](TwitarrController#twarrtlovehandler_) | Add a "love" reaction to the specified Twarrt.
| POST   | [/api/v3/twitarr/:twarrt_id/unreact](TwitarrController#twarrtunreacthandler_) | Remove a LikeType reaction from the specified Twarrt.
| DELETE | [/api/v3/twitarr/:twarrt_id/laugh](TwitarrController#twarrtunreacthandler_) | Remove a LikeType reaction from the specified Twarrt.
| DELETE | [/api/v3/twitarr/:twarrt_id/like](TwitarrController#twarrtunreacthandler_) | Remove a LikeType reaction from the specified Twarrt.
| DELETE | [/api/v3/twitarr/:twarrt_id/love](TwitarrController#twarrtunreacthandler_) | Remove a LikeType reaction from the specified Twarrt.
