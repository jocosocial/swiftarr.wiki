Canonical links are links that should always work, even if we rip out the V3 frontend and replace it with something else. This allows client developers to confidently open web views inside their app, or intercept web links and show an app view instead.

All the canonical routes are GET method routes that return HTML pages. Clients should not, for example, open a web view and directly POST to /logout. Use /api/v3/logout instead.

Also, the current frontend is not designed to operate in a boxed context, where the navigation header is removed and 

## Open Access Routes

These routes do not require any authorization header to access. 

Method | Route | Notes
--- | --- | ---
| GET | /login |
| GET | /createAccount |
| GET | /resetPassword |
| GET | /codeOfConduct |

## Token Access Routes

These routes may be used with Bearer Authentication, where you provide a Token to auth to the server. See `/api/v3/login`. However, these routes will respond with a session cookie, and use the cookie to 

Method | Route | Notes
--- | --- | ---
| GET | /logout |
| GET | /createAltAccount |
| GET | /tweets |
| GET | /tweets/:twarrt_id |

