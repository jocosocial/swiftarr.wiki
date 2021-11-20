FezController is used for both Fezzes and for Seamails. A Seamail chat thread is just a Fez of type `.closed`. The membership in Seamail threads is fixed at creation time, and several of the Fez options (start time, max participants) are just left empty when creating a Seamail thread.

Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/fez/types](FezController#typeshandler_) | Retrieve a list of all values for FezType as strings.
| GET    | [/api/v3/fez/open](FezController#openhandler_) | Retrieve FriendlyFezzes with open slots and a startTime of no earlier than one hour ago.
| GET    | [/api/v3/fez/joined](FezController#joinedhandler_) | Retrieve all the FriendlyFez chats that the user has joined.
| GET    | [/api/v3/fez/owner](FezController#ownerhandler_) | Retrieve the FriendlyFezzes created by the user.
| GET    | [/api/v3/fez/:fez_id](FezController#fezhandler_) | Retrieve information about the specified FriendlyFez.
| POST   | [/api/v3/fez/:fez_id/join](FezController#joinhandler_) | Add the current user to the FriendlyFez. 
| POST   | [/api/v3/fez/:fez_id/unjoin](FezController#unjoinhandler_) | Remove the current user from the FriendlyFez.
| POST   | [/api/v3/fez/:fez_id/post](FezController#postaddhandler_) | Add a FezPost to the specified FriendlyFez.
| POST   | [/api/v3/fez/post/:fezPost_id/delete](FezController#postdeletehandler_) | Delete a FezPost.
| DELETE | [/api/v3/fez/post/:fezPost_id]() | Delete a FezPost.
| POST   | [/api/v3/fez/create](FezController#createhandler_) | Create a FriendlyFez.
| POST   | [/api/v3/fez/:fez_id/cancel](FezController#cancelhandler_) | Cancel a FriendlyFez--different from deletion.
| POST   | [/api/v3/fez/:fez_id/update](FezController#updatehandler_) | Update a fezzes' time, location, description.
| POST   | [/api/v3/fez/:fez_id/user/:user_id/add](FezController#useraddhandler_) | Adds the indicated user to the fez.
| POST   | [/api/v3/fez/:fez_id/user/:user_id/remove](FezController#userremovehandler_) | Removes the indicated user from the fez.
| POST   | [/api/v3/fez/:fez_id/report](FezController#reportfezhandler_) | Creates a Report regarding the specified Fez.
| POST   | [/api/v3/fez/post/:fezPost_id/report](FezController#reportfezposthandler_) | Creates a Report regarding the specified FezPost.
| POST   | [/api/v3/fez/:fez_id/delete](FezController#fezdeletehandler_) | Delete the specified FriendlyFez. Currently mod-only.
| DELETE | [/api/v3/fez/:fez_id](FezController#fezdeletehandler_) | Delete the specified FriendlyFez. Currently mod-only.
| WS     | [/api/v3/fez/:fez_id/socket](FezController#createfezsocket__) | Create a WebSocket for live updates of changes to a fez.
