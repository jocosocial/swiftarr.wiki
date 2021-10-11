There's a lot of methods in this controller, so I've grouped them by the type of object operated on. It's not perfect, as you get a list of forums by providing the category, and get a list of posts by providing the forum.

## Categories

Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/forum/categories](ForumController#categorieshandler_) | Retrieve a list of forum Categories.

## Forums

Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/forum/categories/:category_id](ForumController#categoryforumshandler_) | Retrieve a list of forums in the specifiec Category
| POST   | [/api/v3/forum/categories/:category_id/create](ForumController#forumcreatehandler_) | Creates a new Forum in the specified Category.
| GET    | [/api/v3/forum/:forum_id](ForumController#forumhandler_) | Retrieve a Forum with all its ForumPosts.
| GET    | [/api/v3/forum/post/:post_id/forum](ForumController#postforumhandler_) | Retrieve the ForumData of the specified ForumPost's parent Forum.
| POST   | [/api/v3/forum/:forum_id/rename/:new_name](ForumController#forumrenamehandler_) | Rename the specified Forum to the specified title string.
| POST   | [/api/v3/forum/:forum_id/delete](ForumController#forumdeletehandler_) | Delete the specified Forum.
| DELETE | [/api/v3/forum/:forum_id](ForumController#forumdeletehandler_) | Delete the specified Forum.
| GET    | [/api/v3/forum/forevent/:event_id](ForumController#eventforumhandler_) | Retrieve the Forum associated with an Event, with its ForumPosts
| POST   | [/api/v3/forum/:forum_id/report](ForumController#forumreporthandler_) | Creates a Report regarding the specified Forum.
| GET    | [/api/v3/forum/favorites](ForumController#favoriteshandler_) | Retrieve the Forums in the user's favorites list.
| POST   | [/api/v3/forum/:forum_id/favorite](ForumController#favoriteaddhandler_) | Add the specified Forum to the user's favorite forums list.
| POST   | [/api/v3/forum/:forum_id/favorite/remove](ForumController#favoriteremovehandler_) | Remove the specified Forum from the user's favorite forums list.
| DELETE | [/api/v3/forum/:forum_id/favorite](ForumController#favoriteremovehandler_) | Remove the specified Forum from the user's favorite forums list.
| GET    | [/api/v3/forum/match/:search_string](ForumController#forummatchhandler_) | Retrieve all Forums in all categories whose title contains the specified string.
| GET    | [/api/v3/forum/owner](ForumController#ownerhandler_) | Retrieve a list of all Forums created by the user, sorted by title.

## Posts

Method | Path | Comment
--- | --- | ---
| POST   | [/api/v3/forum/:forum_id/create](ForumController#postcreatehandler_) | Create a new ForumPost in the specified Forum.
| GET    | [/api/v3/forum/post/:post_id](ForumController#posthandler_) | Retrieve the specified ForumPost with full user LikeType data.
| POST   | [/api/v3/forum/post/:post_id/update](ForumController#postupatehandler_) | Update the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/delete](ForumController#postdeletehandler_) | Delete the specified ForumPost.
| DELETE | [/api/v3/forum/post/:post_id](ForumController#postdeletehandler_) | Delete the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/laugh](ForumController#postlaughhandler_) | Add a "laugh" reaction to the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/like](ForumController#postlikehandler_) | Add a "like" reaction to the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/love](ForumController#postlovehandler_) | Add a "love" reaction to the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/unreact](ForumController#postunreacthandler_) | Remove a LikeType reaction from the specified ForumPost.
| DELETE | [/api/v3/forum/post/:post_id/laugh]() | Remove a LikeType reaction from the specified ForumPost.
| DELETE | [/api/v3/forum/post/:post_id/like]() | Remove a LikeType reaction from the specified ForumPost.
| DELETE | [/api/v3/forum/post/:post_id/love]() | Remove a LikeType reaction from the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/report](ForumController#postreporthandler_) | Create a Report regarding the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/bookmark](ForumController#bookmarkaddhandler_) | Add a bookmark of the specified ForumPost.
| POST   | [/api/v3/forum/post/:post_id/bookmark/remove](ForumController#bookmarkremovehandler_) | Remove a bookmark of the specified ForumPost.
| DELETE | [/api/v3/forum/post/:post_id/bookmark](ForumController#bookmarkremovehandler_) | Remove a bookmark of the specified ForumPost.
| GET    | [/api/v3/forum/post/search](ForumController#postsearchhandler_) | Search all ForumPosts that match the filters given in the URL query parameters.
