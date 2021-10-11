Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/events](EventController#eventshandler_) | Retrieve a list of scheduled events.
| GET    | [/api/v3/events/:event_id](EventController#singleeventhandler_) | Retrieve a single event from its ID.
| POST   | [/api/v3/events/:event_id/favorite](EventController#favoriteaddhandler_) | Add the specified Event to the user's favorites list.
| POST   | [/api/v3/events/:event_id/favorite/remove](EventController#favoriteremovehandler_) | Un-favorites an event
| DELETE | [/api/v3/events/:event_id/favorite](EventController#favoriteremovehandler_) | Un-favorites an event.
| GET    | [/api/v3/events/favorites](EventController#favoriteshandler_) | Retrieve the Events in the user's favorites list.
