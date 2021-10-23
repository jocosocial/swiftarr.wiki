Flex authorization means a call works while not logged in, but acts differently when logged in. In the case of BoardgameController, boardgame favorite status is only returned when logged in.

Method | Path | Authorization Header | Comment
--- | --- | --- | ---
| GET   | [/api/v3/boardgames](BoardgameController#getboardgames_) | Flex | Returns an array of boardgames in a structure designed to support pagination.
| GET   | [/api/v3/boardgames/:boardgameID](BoardgameController#getboardgame_) | Flex | Gets a single boardgame referenced by ID.
| GET   | [/api/v3/boardgames/expansions/:boardgameID](BoardgameController#getexpansions_) | Flex | Given a boardgameID for either a base game or an expansion, returns the base game and all expansions.
| POST   | [/api/v3/boardgames/:boardgameID/favorite](BoardgameController#addfavorite_) | Token | Add the specified Boardgame to the user's favorite boardgame list. Must be logged in.
| POST   | [/api/v3/boardgames/:boardgameID/favorite/remove](BoardgameController#removefavorite_) | Token | Remove the specified Boardgame from the user's boardgame favorite list.
| DELETE   | [/api/v3/boardgames/:boardgameID/favorite](BoardgameController#removefavorite_) | Token | Remove the specified Boardgame from the user's boardgame favorite list.




