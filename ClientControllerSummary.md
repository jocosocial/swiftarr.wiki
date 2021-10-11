Method | Path | Comment
--- | --- | ---
| GET    | [/api/v3/client/user/updates/since/:date](ClientController#userupdateshandler_) | Retrieves the UserHeader of all users with a .profileUpdatedAt timestamp later than the specified date. 
| GET    | [/api/v3/client/usersearch](ClientController#usersearchhandler_)  | Bulk retrieves all User.userSearch values.
| GET    | [/api/v3/client/metrics](ClientController#prometheusmetricssource_)   | For use with Prometheus, a server metrics package.
