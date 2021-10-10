Method | Path | Authorization Header | Comment
--- | --- | --- | ---
| POST   | [/api/v3/auth/recovery](AuthController#recoveryhandler_) | None | Attempts to authorize the user using a combination of `User.username` and *any one* of the `User.verification` (registration code), `User.password` or `User.recoveryKey`
| POST   | [/api/v3/auth/login](AuthController#loginhandler_) | Basic | Login handler that utilizes the user's username and password.
| POST   | [/api/v3/auth/logout](AuthController#logouthandler_) | Token | Un-authenticates the user and deletes the user's authentication token.
